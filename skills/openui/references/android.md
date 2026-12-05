# Render OpenUI in a Jetpack Compose app (Android)

Use this when the app is native Android with Jetpack Compose: a `build.gradle(.kts)` project. The OpenUI Kotlin SDK parses OpenUI Lang while it streams and renders it with the app's own composables. It follows `@openuidev/react-lang` 1.3; the backend builds the prompt with `@openuidev/lang-core` 1.3 (1.2.0, the release on npm until then, builds the same prompt for the steps here). It ships no components, no theme, no chat UI, and no prompt builder: the app defines the library, the backend builds the prompt from the library's exported spec, and the app streams each assistant message into an `OpenUIView`.

## Before acting

1. Read `settings.gradle.kts`, the app module's `build.gradle.kts`, and the version catalog. Note the OpenUI plugin version, and the Kotlin, Compose, AGP, and KSP versions.
2. Read the SDK source for that version, which wins over this guide: `packages/kotlin-lang/README.md` and `openui-compose/src/main/kotlin/**/api/` in https://github.com/thesysdev/openui, or the sources jar from Maven Central. If they disagree with this guide, follow the code and tell the user.
3. Use only public API. Never opt in to `@OpenUIInternalApi`, and never build components with `OpenUIComponentDefinition` by hand.

## 1. Install

| Artifact | What |
| --- | --- |
| `io.github.thesysdev:openui-compose` | The Compose runtime: rendering, state, queries, actions, forms |
| `io.github.thesysdev:openui-ksp` | The KSP processor (build time only) |
| `io.github.thesysdev:openui-lang` | Parser and headless runtime, Kotlin stdlib only; `openui-compose` brings it in |
| plugin `io.github.thesysdev.openui` | Adds the runtime, KSP, and the processor; registers `openuiExportSpec` |

The libraries and the Gradle plugin are on Maven Central. Resolve the plugin from Maven Central:

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

Declare the Android and Compose compiler plugins at the supported versions (Android Studio's Compose template already declares both), then apply them:

```kotlin
// build.gradle.kts (root)
plugins {
    id("com.android.application") version "9.5.3" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.4.21" apply false
}
```

```kotlin
// app/build.gradle.kts
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.plugin.compose")   // required
    id("io.github.thesysdev.openui") version "1.3.0"
}
openui { library = "AppLibrary" }               // the library openuiExportSpec writes
```

- Coordinates: Maven group `io.github.thesysdev`, plugin id `io.github.thesysdev.openui`, version `1.3.0`. Packages: `com.openui.annotations` (annotations), `com.openui.compose` (runtime), `com.openui.lang` (parser).
- Add no KSP plugin line and no `openui-compose` or `openui-ksp` dependency: the plugin adds them at its own version. Without the plugin, apply KSP 2.3.14 and add `implementation("io.github.thesysdev:openui-compose:1.3.0")`, `ksp("io.github.thesysdev:openui-ksp:1.3.0")` and `ksp("org.jetbrains.kotlin:kotlin-compiler-embeddable:2.4.21")` (your Kotlin version).
- **Tested versions** (the SDK README lists the same, and they are the only supported ones): Gradle 9.8.2, Android Gradle plugin 9.5.3, Kotlin and the Compose compiler plugin 2.4.21, KSP 2.3.14 (the plugin adds it), AndroidX Compose 1.12.1, compileSdk 37, minSdk 26, JDK 17 or later to run Gradle (17 through 26 tested), Java 17 bytecode. Check the project against the README before upgrading anything.
- AGP 9 compiles Kotlin itself, so the app applies no `org.jetbrains.kotlin.android` plugin. An AGP 8 project has that line; move it to AGP 9.5.3 rather than mixing.
- Compose: use AndroidX Compose 1.12.1 or later, or a Compose BOM that includes it. The SDK depends on Compose Multiplatform 1.12.2, which is AndroidX Compose 1.12 on Android.
- Compose 1.12.1 requires `compileSdk = 37` (the SDK README lists 37.2); with a lower compileSdk the first `assembleDebug` fails. targetSdk can stay lower.

## 2. Define the library

Annotate declarations; the processor generates one value for each, which you register. Annotations are in `com.openui.annotations`, the value types (`OpenUIValue`, `OpenUIObject`, `OpenUIError`, `OpenUIErrorCode`) in `com.openui.lang`, the rest in `com.openui.compose`.

| You write | Generated | The model writes |
| --- | --- | --- |
| `@OpenUIComponent @Composable fun FlightCard(...)` | `FlightCardComponent` | `FlightCard("LHR", ...)` |
| `@OpenUIModel data class Series(...)` | `SeriesModel` | `Series("a", [1])` |
| `@OpenUIAction data class CopyToClipboard(...)` | `CopyToClipboardAction` | `@CopyToClipboard("x")` |
| `@OpenUIFunction fun formatPrice(...): String` | `FormatPriceFunction` | `@FormatPrice(9.5, "EUR")` |
| `@OpenUITool data class SearchFlights(...)` | `SearchFlightsTool` | `Query("search_flights", {...}, [])` |
| the Gradle module `:app` | `AppOpenUI`: all of the above | |

A component's parameters, in order, are its props. The KDoc summary (its first paragraph) describes it; `@param x text` describes a prop. A tag is read only at the start of a line: put each `@param` on its own line, or its text joins the summary. `modifier: Modifier` is the only non-prop parameter.

- **`@param` and `@property` text is not in the prompt.** It goes into the spec's JSON schema (`description` on each prop or tool argument), but lang-core's `generateSystemPrompt` prints only `Name(signature) — summary` per component and the summary per tool. Put what the model must know in the summary ("from and to are airport codes such as DEL") or in `additionalRules` (section 7). For example, a `Departure airport code.` description on `from` never reaches the model, which may then fill `from` with a value such as "06:10 — Air India".

```kotlin
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import com.openui.annotations.OpenUIComponent
import com.openui.compose.OpenUIActionPlan
import com.openui.compose.OpenUIChildren

enum class Cabin { economy, business }

/**
 * One flight result. price is in the currency's major unit.
 * @param onBook what booking this flight does
 */
@OpenUIComponent @Composable
fun FlightCard(
    from: String,
    to: String,
    price: Double? = null,
    cabin: Cabin = Cabin.economy,
    onBook: OpenUIActionPlan? = null,
    modifier: Modifier = Modifier,
) {
    Text("$from → $to", modifier.clickable(enabled = onBook != null) { onBook?.invoke() })
}

/** A screen with a title and any components. */
@OpenUIComponent @Composable
fun Screen(title: String, children: OpenUIChildren, modifier: Modifier = Modifier) {
    Column(modifier) {
        Text(title, style = MaterialTheme.typography.titleMedium)
        children.forEach { it.Content() }
    }
}
```

A root that mixes kinds (text, cards, a form) takes `OpenUIChildren`. A typed list such as `flights: List<FlightCardComponent>` takes those components only, and the model must pass the list itself (`Screen("Flights", list)`), not a list inside a list.

| Kotlin | The model sees |
| --- | --- |
| `String`, `Boolean`, `Int`, `Long`, `Double` | `string`, `boolean`, `number` |
| `x: T? = null`, `x: T = <constant>` | `x?: T` (with the schema default) |
| `enum class Cabin { economy, business }` | `"economy" \| "business"` (entry names) |
| `List<T>`, `Map<String, T>` | `T[]`, `Record<string, T>` |
| plain `data class ImageRef(val src: String, val alt: String? = null)` | `{src: string, alt?: string}` |
| `List<FlightCardComponent>`, `List<Series>` | `FlightCard[]`, `Series[]` (those only; a root that mixes kinds takes `OpenUIChildren`) |
| `OpenUIChildren`, `OpenUIValue` | `any[]`, `any` |
| `OpenUIActionPlan? = null`, `OpenUIBinding<Int>`, `OpenUIRules? = null` | `ActionExpression`, `$binding<number>`, a rules object |
| a `sealed interface` | a union, cases in declaration order |

- **Unions:** each case is a `@JvmInline value class` (a component handle or a value), a data class, or a `data object` literal. The first case that fits wins; `when` is exhaustive. Order cases from the narrowest: a `String` case placed before an enum case (`value class Size(val v: Cabin)`) captures the enum's values too, and two cases of the same shape make the second unreachable.

  ```kotlin
  sealed interface Leading {
      @JvmInline value class Label(val v: String) : Leading
      @JvmInline value class Card(val v: FlightCardComponent) : Leading
  }
  ```

- **Names:** `@OpenUIName("x")` sets the name the model sees on a component, model, action, function, tool, parameter (`@OpenUIName("in") val inside: String`), or enum entry (`@OpenUIName("premium-economy") premiumEconomy`). On an enum, sealed interface, or data class it prints by name only: its schema sits in the spec's `$defs`, which the prompt does not print. Describe the cases in the component's KDoc summary then, or leave the type unnamed so the prompt prints them inline.
- **Previews and tests:** `FlightCardComponent.preview("LHR", "CDG")`, `OpenUIBinding.preview(3)`, `OpenUIActionPlan.preview { }`, `OpenUIChildren.preview({ ... })`.
- **The handle:** `XComponent` holds the props as typed fields; `invoke()` renders it. Equal props give equal handles, so composables skip. Do not mutate a list after passing it.
- **Required props:** a component whose required prop is missing or `null` is dropped; one whose required prop is a `$variable` or query result without a value yet renders nothing until it arrives. Make a prop optional when the view should show before it is written.
- **Runtime values** of the wrong type (`$var`, query result) are not reported: a required prop then has no value, an optional one its default.
- Suppress ktlint/detekt enum-naming warnings for OpenUI enums: entry names are wire values.

### Models and unions, complete

```kotlin
/** One series of a chart. values align with the chart's labels. */
@OpenUIModel data class Series(val name: String, val values: List<Double>)

/** A line chart. labels are the x-axis categories, in order. */
@OpenUIComponent @Composable
fun LineChart(labels: List<String>, series: List<Series>, modifier: Modifier = Modifier) {
    Column(modifier) {
        series.forEach { s -> Text("${s.name}: ${s.values.joinToString()}") }   // draw with the app's chart library
    }
}

data class ImageRef(val src: String, val alt: String? = null)

/** What leads a row: a text, an image, or a flight. */
sealed interface Leading {
    @JvmInline value class Label(val v: String) : Leading
    @JvmInline value class Image(val v: ImageRef) : Leading
    @JvmInline value class Flight(val v: FlightCardComponent) : Leading
}

/** A list row. */
@OpenUIComponent @Composable
fun ListRow(leading: Leading, title: String, modifier: Modifier = Modifier) {
    Row(modifier) {
        when (leading) {
            is Leading.Label -> Text(leading.v)
            is Leading.Image -> AsyncImage(leading.v.src, leading.v.alt)   // the app's image loader
            is Leading.Flight -> leading.v()
        }
        Text(title)
    }
}
```

The prompt lists `Series(name: string, values: number[])`, `LineChart(labels: string[], series: Series[])`, and `ListRow(leading: string | {src: string, alt?: string} | FlightCard, title: string)`. With `@OpenUIName("Leading")` on the interface, the prompt prints only `ListRow(leading: Leading, title: string)`: the cases are in the spec, not the prompt, so say them in `ListRow`'s summary (`/** A list row. leading is a text, an image {src, alt?}, or a FlightCard. */`).

- Register `SeriesModel` with the components: `components = listOf(ScreenComponent, LineChartComponent, ListRowComponent, FlightCardComponent, SeriesModel)`. A model renders nothing; its parent reads its fields.
- A union case is a `@JvmInline value class` holding one value (a component handle, a value, or another union, flattened), a data class (an object), or a `data object` (a literal, named with `@OpenUIName`). A case cannot hold null or itself.
- A children list in a union is `Kids(val v: List<Node>)`, one per union, never `OpenUIChildren`.
- When every case holds a component, `<Union>.invoke()` is generated.
- Data class props may hold components and nested lists (`List<List<ButtonComponent>>`). Components cannot go in a map, in an object inside a list, or in an action, tool, or function param.

### Children

```kotlin
@OpenUIComponent @Composable
fun Section(title: String, children: OpenUIChildren, modifier: Modifier = Modifier) {
    Column(modifier) {
        children.forEach { child ->
            val tab = child.component(TabItemComponent)   // typed props, or null
            if (tab != null) Text(tab.label) else child.Content()
        }
    }
}
```

- `child.typeName` names the component; `child.value` is a non-component item as written.
- `OpenUIValueContent(value)` renders an `OpenUIValue` like react-lang's `renderNode`. Tool results shaped like components stay data.
- The SDK keys children by position, like React. Do not re-key them by a prop in a `LazyColumn`.

## 3. Actions

Call an `OpenUIActionPlan?` from the control: `onBook?.invoke()`. Steps run in order (`@ToAssistant`, `@OpenUrl`, `@Set`, `@Reset`, `@Run`, library actions); an unknown step is skipped.

- `LocalOpenUITrigger.current(label, plan, validateForm = true, itemContext)` validates the enclosing form first and, with no plan, sends `label` as the next message. `itemContext` adds `Selected item: <JSON>` to `@ToAssistant` steps.
- Presses also run while streaming, as in React. Disable controls with `LocalOpenUIIsStreaming.current`.

A library action is a data class:

```kotlin
/** Copy text to the clipboard. */
@OpenUIAction data class CopyToClipboard(val text: String)

val appActions: OpenUIActionHandlers = openUIActions { on(CopyToClipboardAction) { clipboard.setText(AnnotatedString(it.text)) } }   // a ClipboardManager
```

A handled action skips `onAction`. Everything else arrives as a closed `OpenUIActionEvent`:

```kotlin
onAction = { event ->
    when (event) {
        // context: the @ToAssistant context (OpenUIValue?); formState: an OpenUIStateSnapshot? ({form: {field: {value}}})
        is OpenUIActionEvent.ContinueConversation ->
            vm.send(event.message, event.context?.toJson(), event.formState?.toJson())
        is OpenUIActionEvent.OpenUrl -> if (isTrusted(event.url)) uriHandler.openUri(event.url)   // url: String
        is OpenUIActionEvent.Custom -> log(event.name, event.params)
    }
}
```

The renderer opens no link. `@OpenUrl` reaches the app only as `OpenUrl`, and only for http and https.

- **`ContinueConversation(message, context, formName, formState, item)`:** send `message` (the same as `humanFriendlyMessage`) as the next user turn, **with `context`** and `formState`. `context` is the second argument of `@ToAssistant("Book this flight", {id: f.id, airline: f.airline})`: the only record of which item was pressed. Drop it and the model has to guess on the next turn, and may book a different flight. Serialize it with `context?.toJson()`, and `formState` with `toJson()`. `params` is `{context}` when there is one, else the pressed list row's `item`, else `{}`.
- **One way to write the user turn:** `message`, then `Context: <context JSON>` and `Form state: <formState JSON>` on their own lines when present. React's chat sends the same three values (`buildActionUserMessage` in react-ui). The model reads plain text; any clear format works if every turn uses the same one.
- Like react-lang, two fast presses of a button send two events; guard double submits in your `onAction` handler (or your button) if each press costs a model turn.

## 4. Forms

A field takes `name`, `rules: OpenUIRules? = null`, and a binding, and calls `rememberOpenUIField`, which returns an `OpenUIField<T>` (`value`, `error`, `enabled`, `focusChanged()`, `validate()`; also a `MutableState<T>`, so `var x by field` works). Read and write only the field, never the raw binding:

```kotlin
/** Passenger email. */
@OpenUIComponent @Composable
fun EmailField(name: String, rules: OpenUIRules? = null, value: OpenUIBinding<String?>, modifier: Modifier = Modifier) {
    val field = rememberOpenUIField(name, value, rules)
    OutlinedTextField(
        field.value ?: "", { field.value = it },
        modifier.onFocusChanged { field.focusChanged(it.isFocused) },
        enabled = field.enabled,
        isError = field.error != null,
        supportingText = field.error?.let { { Text(it) } },
    )
}
```

- Rules: `required`, `email`, `url`, `numeric`, `min`, `max`, `minLength`, `maxLength`, `pattern`.
- Pass every focus event; blur validates. Choice controls call `field.validate()` after each pick. One `rememberOpenUIField` per field.
- A form component wraps its children in `OpenUIForm`; `submit` validates, then runs the action:

```kotlin
/** A booking form. Put the fields in fields. */
@OpenUIComponent @Composable
fun BookingForm(name: String, fields: OpenUIChildren, submitLabel: String = "Book", onSubmit: OpenUIActionPlan? = null, modifier: Modifier = Modifier) {
    OpenUIForm(name) {
        Column(modifier) {
            fields.forEach { it.Content() }
            Button(onClick = { submit(submitLabel, onSubmit) }, enabled = !LocalOpenUIIsStreaming.current) { Text(submitLabel) }
        }
    }
}
```

### A Form and a Button, complete

A generic form and a submit button the model can combine with any fields. Material owns `Button`, so name the functions differently and give the model the usual names with `@OpenUIName`. The generated handle follows the function name, not the model's name: register `AppFormComponent` and `AppButtonComponent`, not `FormComponent`.

```kotlin
/** A form. Put its fields and its submit Button in children. */
@OpenUIName("Form")
@OpenUIComponent @Composable
fun AppForm(name: String, children: OpenUIChildren, modifier: Modifier = Modifier) {
    OpenUIForm(name) {
        Column(modifier, verticalArrangement = Arrangement.spacedBy(12.dp)) { children.forEach { it.Content() } }
    }
}

/** A button. action runs on press; without one, the label is sent as the next message. */
@OpenUIName("Button")
@OpenUIComponent @Composable
fun AppButton(label: String, action: OpenUIActionPlan? = null, modifier: Modifier = Modifier) {
    val trigger = LocalOpenUITrigger.current
    Button(
        onClick = { trigger(label, action, validateForm = true) },   // validates the enclosing Form first
        modifier = modifier,
        enabled = !LocalOpenUIIsStreaming.current,
    ) { Text(label) }
}
```

The model writes `root = Form("booking", [EmailField("email", {required: true, email: true}), Button("Book", Action([@ToAssistant("Book it")]))])`. A press validates the form's fields, then reaches `onAction` as `ContinueConversation` with `formName` `"booking"` and the fields in `formState`.

- A field registers with its form while it is shown; a field never composed is not validated.
- Two-way values outside forms: `count: OpenUIBinding<Int>`, read and written through `count.value`.

## 5. Functions and tools

```kotlin
/** Format an amount with its currency code. */
@OpenUIFunction fun formatPrice(amount: Double, currency: String = "EUR"): String = "$currency $amount"
```

A function is pure and synchronous. A throw is a null result with `runtime-error`.

```kotlin
data class Flight(val id: String, val from: String, val to: String, val price: Double)

/**
 * Search flights between two airports. Dates are YYYY-MM-DD.
 * @property date the departure date
 */
@OpenUITool data class SearchFlights(val from: String, val to: String, val date: String? = null) : OpenUITool.Returns<List<Flight>>

val appTools = openUITools { on(SearchFlightsTool) { args -> api.searchFlights(args.from, args.to, args.date) } }
```

- The tool name is the class name in snake_case (`search_flights`) or `@OpenUIName`. `Returns<Unit>` has no result.
- A tool's argument and result types are plain data classes (`Flight` above), the same rule as iOS's `@OpenUIModel(.inline)`. An `@OpenUIModel` there is a KSP error (`... has type X, which OpenUI cannot fill`).
- Handlers may suspend and run on the main thread, behind the app's own authentication. A handler that throws reports `tool-error`. With `tools` passed, a name nothing handles reports `tool-not-found` when the model calls it. Without `tools` (react-lang without a `toolProvider`), queries keep their defaults and `onError` reports nothing, so pass `tools` on every message view.
- `OpenUIToolProvider { name, args -> ... }` plugs in a dynamic source (MCP). `tool("name") { }` handles a tool by name, but that tool is not in the spec.
- Queries run after the stream ends; while streaming they read null. Use string IDs: numbers lose precision above 2^53.

## 6. Assemble the library

```kotlin
val AppLibrary = OpenUILibrary(
    root = ScreenComponent,
    components = listOf(
        ScreenComponent, FlightCardComponent, EmailFieldComponent, BookingFormComponent,
        AppFormComponent, AppButtonComponent,
    ),
    componentGroups = listOf(OpenUIGroup("Travel", listOf(ScreenComponent, FlightCardComponent), notes = listOf("- Show each result as a FlightCard."))),
    functions = listOf(FormatPriceFunction),
    actions = listOf(CopyToClipboardAction),
    tools = listOf(SearchFlightsTool),
)
```

- Or everything the module declares, in source order: `OpenUILibrary(AppOpenUI, root = ScreenComponent)`.
- Register generated values only; `::FlightCard` and `Series::class` do not compile. Build it once, as a top-level `val`.
- A duplicate name, a root not in `components`, or a group naming an unknown component throws `OpenUILibraryException` when built.
- `baseLibrary.extend(components = ...)` adds to a library and keeps its root. It never replaces a name.

## 7. Export the spec and build the prompt on the backend

```sh
./gradlew :app:openuiExportSpec -Popenui.specFile=backend/openui-spec.json
```

The path is relative to the root project; without `-Popenui.specFile` the spec goes to `app/build/openui/openui-spec.json`. `-Popenui.variant=<variant>` picks the Android variant. In CI, export and run `git diff --exit-code` on the committed copy. In code, the same JSON is `library.specJson`.

The spec is lang-core's `LibrarySpec` plus `tools` (no key when there are none). The backend builds the prompt with `@openuidev/lang-core`:

```ts
import { readFileSync } from "node:fs";
import { generateSystemPrompt } from "@openuidev/lang-core";

const spec = JSON.parse(readFileSync("openui-spec.json", "utf8"));
const today = new Date().toISOString().slice(0, 10);
const systemPrompt = generateSystemPrompt({
  library: spec,
  promptOptions: {
    tools: spec.tools ?? [],
    // Examples in YOUR components. These fit the library above: Screen(title, children),
    // FlightCard(from, to, price?, cabin?, onBook?), Form(name, children), EmailField(name, rules?, value?),
    // Button(label, action?).
    toolExamples: [
      `root = Screen("Flights LHR → CDG", [list])
flights = Query("search_flights", {from: "LHR", to: "CDG", date: "2026-01-10"}, [])
list = @Each(flights, "f", FlightCard(f.from, f.to, f.price, "economy", @ToAssistant("Book flight " + f.id, {id: f.id})))`,
      `root = Screen("Book flight BA-304", [card, bookForm])
card = FlightCard("LHR", "CDG", 89)
bookForm = Form("booking", [email, confirm])
email = EmailField("email", {required: true, email: true})
confirm = Button("Confirm booking", @ToAssistant("Confirm booking for BA-304"))`,
    ],
    additionalRules: [
      `Today is ${today}.`,
      "Use ONLY the components listed under Components. FormControl, Input, Select, SelectItem and TextContent do not exist in this app: put fields such as EmailField and the submit Button directly in Form's children list, Form(name, [fields..., button]).",
    ],
  },
});
```

**Always pass `toolExamples` (or `examples`) and `additionalRules`.** Here is why:

- **The prompt teaches React components your library lacks.** Whenever tools are present (`toolCalls` and `bindings` default on), `generateSystemPrompt` appends `## Interactive Filters` and `## Forms` sections written with react-ui's `FormControl`, `Input`, `Select`, `SelectItem`, and `Form("contact", submitBtn, [fields])`, and its Mutation rules show `TextContent("Saving...")`, whatever the library defines (lang-core `src/parser/prompt.ts`, `interactiveFiltersSection` and the `if (toolCalls && bindings)` block in `generatePrompt`). With only `tools`, the model writes `Form("booking", submitBtn, [FormControl(..., Input(...)), ...])`, which reports `excess-args` and `type-mismatch` on `Form` and drops the whole form. `toolExamples` does not remove those sections, so pass both the examples and the `additionalRules` line above. Name your own field components in that rule. The code path is shared, so a React app with a custom library that lacks those components gets the same sections.
- `bindings: false` also removes those sections, but it removes `$variables`, `@Set`, and `@Reset` from the prompt too. Use it only for a library with no bindings.
- **A library with `OpenUIBinding` props and no tools needs `bindings: true` in `promptOptions`.** `bindings` defaults to on only when tools are present, so without tools the prompt never teaches `$note = ""` declarations, `@Set`, or `@Reset`, and the model cannot wire a field to a `$variable`. With no tools, `bindings: true` adds those and the built-in functions, but not the `## Forms` and `## Interactive Filters` sections, which need tools too. Also show a `$variable` declaration in an example.
- **The Action section's examples always use `Button(...)`** when the section is printed (`Button("Ask", @ToAssistant(...))`), whatever the library defines. If your button has another name, or the model should press something else, show your own control with an action in `examples` and name it in `additionalRules`.
- **Today's date.** Without it the model guesses the year and writes a past date such as `date: "2025-07-24"` for "tomorrow". Build the prompt per request (or per day) so the date stays current.
- **Examples teach the real shapes.** Write each example with your own components, positional arguments in declaration order, and your tool names. The model copies literal values from examples (such as the example's price, 89), so keep example data obviously sample data.
- **Domain hints** that would be `@param` text (airport codes, units, ID formats) go in the component summary or in `additionalRules`, since `@param` text is not printed (section 2).
- Read the generated prompt once (`console.log(systemPrompt)`): every component the prompt names must exist in your library.

- `promptOptions.tools` replaces the spec's tools. To add tools the backend runs, list both: `[...(spec.tools ?? []), ...serverTools]`.
- Route the model call through Gateway; see [ios.md](ios.md#7-export-the-spec-and-build-the-prompt-on-the-backend) for a streaming route and [gateway.md](gateway.md) for models, BYOK, and storage. Send the full prompt built above, not `cloud: true`: cloud mode sends only `examples`, `preamble`, and `additionalRules`, so the library's tools and `toolExamples` would be lost. Keep API keys on the backend; the app never holds one.
- Stream pure OpenUI Lang to the app as SSE `data:` frames (`{"delta": ...}`, then `{"done": true}`, or `{"error": ...}`). No prose, no code fences. If the backend runs its own tools, send `: keep-alive` while they run and hold back a round's text until it ends without a tool call.
- Send history with assistant turns as their OpenUI Lang, and a press's `context` and `formState` with the next user turn.

## 8. Render a streamed message

One `OpenUIView` per assistant message. Pass the whole text so far on every chunk, and `isStreaming = false` when the reply ends. The app owns the transport; for example, a ViewModel reading the backend's SSE with OkHttp:

- **Reaching a local backend.** On the emulator, `localhost` is the emulator itself; the host machine is `10.0.2.2` (for example `http://10.0.2.2:3000/api/chat`). On a physical device, run `adb reverse tcp:3000 tcp:3000` and use `localhost`, or use the machine's LAN IP.
- **Android 17 (targetSdk 37).** Reaching `10.0.2.2` or a LAN address needs the `ACCESS_LOCAL_NETWORK` permission, declared in the manifest and requested at run time; without it the request times out with no error. Or run `adb reverse tcp:3000 tcp:3000` and use `http://localhost:3000` on the emulator too, with cleartext allowed for `localhost`.
- **Cleartext HTTP.** Android blocks plain `http://` by default. For a development backend, allow it for that host only with `res/xml/network_security_config.xml`:

  ```xml
  <network-security-config>
      <domain-config cleartextTrafficPermitted="true">
          <domain includeSubdomains="false">10.0.2.2</domain>
      </domain-config>
  </network-security-config>
  ```

  and `android:networkSecurityConfig="@xml/network_security_config"` on `<application>` in the manifest (plus the `INTERNET` permission). Production uses HTTPS and needs neither.

```kotlin
data class ChatMessage(val id: String, val text: String, val isStreaming: Boolean, val savedState: String? = null)

class ChatViewModel(private val http: OkHttpClient) : ViewModel() {
    val messages = mutableStateListOf<ChatMessage>()

    fun send(text: String, context: String?, formState: String?) {
        val reply = ChatMessage(id = UUID.randomUUID().toString(), text = "", isStreaming = true)
        messages += reply
        viewModelScope.launch(Dispatchers.IO) {
            try {
                http.newCall(buildRequest(text, context, formState)).execute().use { res ->
                    val source = res.body!!.source()
                    while (true) {
                        val line = source.readUtf8Line() ?: break
                        if (!line.startsWith("data: ")) continue
                        val delta = JSONObject(line.removePrefix("data: ")).optString("delta", "")
                        if (delta.isNotEmpty()) withContext(Dispatchers.Main) { update(reply.id) { it.copy(text = it.text + delta) } }
                    }
                }
            } finally {
                withContext(Dispatchers.Main + NonCancellable) { update(reply.id) { it.copy(isStreaming = false) } }
            }
        }
    }

    // What AssistantMessage calls:
    fun handle(event: OpenUIActionEvent) = when (event) {
        is OpenUIActionEvent.ContinueConversation -> send(event.message, event.context?.toJson(), event.formState?.toJson())
        is OpenUIActionEvent.OpenUrl -> Unit      // open it in the UI layer after checking the host (section 3)
        is OpenUIActionEvent.Custom -> Unit
    }
    fun report(id: String, errors: List<OpenUIError>) { /* log, or send to the model to repair the reply */ }
    fun saveState(id: String, json: String) = update(id) { it.copy(savedState = json) }   // and persist it

    private fun update(id: String, change: (ChatMessage) -> ChatMessage) {
        val i = messages.indexOfFirst { it.id == id }
        if (i >= 0) messages[i] = change(messages[i])
    }
}
```

The message view:

```kotlin
@Composable
fun AssistantMessage(message: ChatMessage, vm: ChatViewModel) {
    val state = rememberOpenUIState(message.savedState)
    OpenUIView(
        message.text, message.isStreaming, AppLibrary,
        state = state,
        tools = appTools,
        actions = appActions,
        onAction = vm::handle,
        onError = { errors -> vm.report(message.id, errors) },
        onStateUpdate = { vm.saveState(message.id, it.toJson()) },   // it: the OpenUIStateSnapshot now
    )
}

LazyColumn { items(messages, key = { it.id }) { AssistantMessage(it, vm) } }
```

- While streaming, controls are disabled, queries wait, and no errors are reported. Setting `isStreaming = false` runs queries and reports errors.
- Text that extends the previous text parses incrementally, once per frame; other text (an edit, a regeneration) replaces it and keeps state and query results.
- `tools`, `actions`, and lambdas may be built inline; the latest are used when they fire.

### Loading and failure UI

The trailing lambda's receiver is `OpenUIViewScope`; `query` is an `OpenUIQueryState` (`isLoading`, `errors`, `isRetrying`, `retry()`):

```kotlin
OpenUIView(message.text, message.isStreaming, AppLibrary) {
    Content()
    if (query.errors.isNotEmpty()) Button(onClick = query::retry) { Text(if (query.isRetrying) "Retrying" else "Retry") }
}
```

`Content()` is dimmed while a query loads and hidden after one fails. `DefaultContent()` is the default: a spinner while loading, defaults after a failure. Inside a component, `LocalOpenUIQuery.current` and `LocalOpenUIQueryLoading.current` give the same state.

### Saved state

- Keep one state per message: `rememberOpenUIState(message.savedState)` inside the message's item, with the `LazyColumn` keyed by message id. It survives recomposition, rotation, and process death, but a state remembered next to the view leaves with it: a message scrolled away and back starts its runtime fresh (query results fetched again, a plan waiting on a mutation stopped), like React remounting a `Renderer`.
- To keep a message's query and mutation results while it is scrolled away (and, from a ViewModel, across rotation), keep an `OpenUIState` per message in the ViewModel and `close()` it when the message is discarded; `addCloseable(state)` closes it with the ViewModel:

  ```kotlin
  class ChatViewModel : ViewModel() {
      private val states = mutableMapOf<String, OpenUIState>()
      fun stateFor(message: ChatMessage): OpenUIState =
          states.getOrPut(message.id) { OpenUIState(message.savedState).also { addCloseable(it) } }
      fun remove(id: String) { states.remove(id)?.close() }
  }

  OpenUIView(message.text, message.isStreaming, AppLibrary, state = vm.stateFor(message), onStateUpdate = { vm.saveState(message.id, it.toJson()) })
  ```

  Only polling pauses while the message is away. A state from `rememberOpenUIState` called above the `LazyColumn` (inside `key(message.id)`) works the same within one screen.
- Persist the JSON from `onStateUpdate` with the message, and pass it back as `saved`. Feeding each saved JSON straight back does not reset the message; a `saved` that arrives later loads only while the user has not edited the message. The JSON is an object: `$` keys are `$variables` (declared defaults included once a user change writes it), other keys are forms, as in `{"$plan": "free", "booking": {"email": {"value": "a@example.com"}}}`. A state over 4,096 characters of JSON is not put in the Bundle and reports a `size-limit` warning: persist it yourself.
- `OpenUIStateSnapshot.fromJson(json)` throws `OpenUIException` on invalid JSON or JSON that is not an object; `rememberOpenUIState(saved)` and `OpenUIState(saved)` start empty for such a `saved`. `state.snapshot` is the state now (an `OpenUIStateSnapshot`); `state.toJson()` its JSON.

### Errors

`onError(list)` fires after streaming and whenever the list changes. An empty list can arrive before a query has finished and failed, so judge by the last call, not the first empty one. Each `OpenUIError` has `code` (`code.wire`: `missing-required`, `type-mismatch`, `unknown-component`, `tool-error`, `tool-not-found`, `size-limit`, …), `message`, `hint`, `source`, `statementId`, `component`, `path`, `toolName`, and `severity`. Send them to the model to repair the reply, or log them.

`code` is an enum (`OpenUIErrorCode`). `"${error.code}"` prints the entry name (`TypeMismatch`); `error.code.wire` is the wire code (`type-mismatch`), the one lang-core and React use. `error.toString()` is `type-mismatch: <message>`:

```kotlin
onError = { errors ->
    errors.forEach { Log.w("OpenUI", "${it.code.wire} ${it.statementId ?: "-"}: ${it.message} ${it.hint ?: ""}") }
}
```

### Safety limits

Model output is untrusted. Past a limit the view renders what fits, reports `size-limit` or `depth-limit`, and never crashes: 1,048,576 bytes of text, 10,000 rendered components and child values per message, 65,536 characters in one text, nesting 128 deep, 1,000,000 evaluation steps, 20 polling queries (at most once a second). The limits are fixed.

## Differences from React

Typed props make the native renderers stricter than react-lang by design:

- A value that fits no union case is a `type-mismatch` and is dropped; react-lang passes it through. A number or boolean given to a `String` prop or to a union with a `String` case becomes its text (`42` → `"42"`); function, action, and tool arguments are not converted.
- A wrong child in a typed slot (`List<FlightCardComponent>`) is dropped. A lone component in a list slot is a `type-mismatch`.
- A plain list is not an action plan: the action prop reads null and the press still sends the label.
- A typed binding reads only values of its type; a `$var` holding a string in a number binding reads the empty value.
- A required prop that reads null (a query not run while streaming, a runtime string where a number is required, a throwing function) renders nothing for that component until a value arrives.
- Inline objects keep only their declared keys. Map values of the wrong type are left out. An `Int` prop given 2.6 reads 3 with a `type-mismatch` warning. A `List<Double>` cannot hold null; declare `List<Double?>`.
- A typed enum cannot hold a partial value while streaming; it is checked when its text is complete.
- A form with nothing stored, such as one whose fields are all bound to `$variables`, submits the whole page state with its `$variables`, as react-lang does. A shown literal value is stored and submitted. A form renamed by an edit drops its old entry.
- `onStateUpdate` fires once per change (react-lang twice for a field edit), never for defaults or restore.
- `mergeStatements` skips an incomplete patch statement (unclosed string or bracket) instead of merging it.
- A plan stops when its message is replaced. A mutation's tool call is not cancelled when the view leaves; the rest of the plan stops.
- Names are own keys: `constructor` and `__proto__` are ordinary names. Host values (tool results, app JSON) are never read as components, plans, or bindings.
- No error boundary: composables cannot catch. No `prompt()`: the backend builds the prompt.

## Diagnostics and what to write instead

openui-ksp rejects what the model cannot write, points at the declaration or parameter, and generates nothing for it. The common ones:

| You wrote | Write instead |
| --- | --- |
| `onTap: () -> Unit` | `onTap: OpenUIActionPlan? = null`, called as `onTap?.invoke()` |
| `content: @Composable () -> Unit` | `content: OpenUIChildren`, rendered with `content.forEach { it.Content() }` |
| `Date`, `LocalDate`, `Instant` | `String` (an ISO date), parsed in the body |
| `Color` | `String` (a colour name or hex) or an enum |
| `Pair`, `Triple`, a plain class | a data class (an object) |
| a view model, a service, a repository | read it in the body (`viewModel()`) or from a `CompositionLocal` |
| `gap: Dp = 8.dp` | `gap: Double = 8.0`, converted with `.dp` in the body (`Dp` is not a prop type) |
| `gap: Double = Spacing.md`, `title: String = "$a b"` | a constant (`= 8.0`), or `= null` and the default in the body |
| `value: OpenUIBinding<Int>? = null`, a binding with a default | `value: OpenUIBinding<Int?>` |
| a union case not declared inside its `sealed interface` | declare it inside; the prompt lists cases in that order |
| a union case that is a plain class | `@JvmInline value class X(val v: T)`, a data class, or a `data object` |
| an object or union that contains itself | take a component handle or a list |
| an `@OpenUIFunction` that is a member, an extension, or generic | a top-level, non-generic function |
| an Int enum entry without an integer literal | `Low(1)` |
| `openui { library = "X" }` naming a local or nested `val` | a top-level `val` or one in a top-level object |

Library mistakes found at run time throw `OpenUILibraryException` with the component, prop, action, or tool that does not match. `OpenUILibrary(components = listOf(::FlightCard))` is not a processor error but a Kotlin type error: register the generated `FlightCardComponent`.

## Common mistakes

- **A lone component where a list is declared.** `Screen("Flights", FlightCard(...))` against `children: any[]` (or a typed `flights: FlightCard[]`) is a `type-mismatch`, and nothing renders. Fix the KDoc or an example so the model writes `[FlightCard(...)]`. Do not loosen the prop to `OpenUIValue`.
- **Re-keying children.** A child's identity is its position, like a React key. Keys from props remount children and lose their state while streaming.
- **Non-constant defaults.** Defaults must be literals, enum entries, `null`, `emptyList()` or `listOf(...)` of literals, or an empty map (`emptyMap()` or `mapOf()`). A `const val` reference and a `mapOf` with entries are not accepted. Otherwise write `= null` and default in the body.
- **Renaming a parameter.** The Kotlin name is the wire name. Keep the old one with `@OpenUIName("old")`. Add props at the end only; stored messages are positional.
- **Ignoring KSP diagnostics.** A processor error points at the declaration with its fix (`Date`, `Color`, lambdas, `Pair` are rejected), and nothing is generated for it. One such error stops generation for the whole module, so the build also prints many `Unresolved reference: XComponent` errors: fix the first `OpenUI:` error and ignore the rest. Generated names stay red in the IDE until the first build.
- **Adding KSP by hand.** With the plugin, extra KSP or `openui-ksp` lines conflict. The Compose compiler plugin is still required.
- **File annotations.** `@file:OptIn(ExperimentalFoundationApi::class)`, `@file:Suppress(...)` and other file annotations work in a file with `@OpenUIComponent`s: the generated code copies the file's imports past them.
- **Wrong package names.** Imports are `com.openui.annotations.*`, `com.openui.compose.*`, and `com.openui.lang.*` for the value types (`OpenUIValue`, `OpenUIError`), the plugin id `io.github.thesysdev.openui`, the Maven group `io.github.thesysdev`. The field type is `OpenUIField`, not `OpenUIFieldValue`.
- **ViewModel states never closed.** An `OpenUIState` the app keeps runs its message's fetches until `close()`; register it with `addCloseable` or close it when the message is removed.
- **Streaming wrong.** Passing only the delta, one `OpenUIView` for several messages, or never sending `isStreaming = false` (queries never run, errors never arrive).
- **A tool with a handler but not in `tools`.** It is not in the spec, so the model never calls it. A tool in the spec with no handler fails with `tool-not-found` when `tools` is passed; without `tools`, the query stays empty and nothing is reported.
- **Expecting the SDK to open links.** Handle `OpenUrl` in `onAction`.
- **Model output uses `FormControl`, `Input`, `Select`, or `Form(name, button, [fields])`.** lang-core's prompt taught it react-ui's forms (section 7). Add the `additionalRules` line and examples in your components; do not add look-alike components.
- **Sending only `humanFriendlyMessage`.** The `@ToAssistant` context is lost and the next turn does not know which item was pressed. Send `context` with the turn.
- **Hints in `@param` text.** It is not in the prompt. Move hints into the KDoc summary or `additionalRules`.
- **No date in the prompt.** Relative dates ("tomorrow") resolve to the model's training year. Add `Today is <date>.` to `additionalRules`.
- **Logging `code` instead of `code.wire`.** It prints `TypeMismatch`, not the documented `type-mismatch`.
- **Stale spec.** Blank renders and `unknown-component` usually mean the backend's spec is older than the app's library.

## Verify

1. `./gradlew :app:assembleDebug` succeeds with no KSP errors.
2. `./gradlew :app:openuiExportSpec` writes the spec; read its signatures: names, prop order, required props, root, tools.
3. Build the prompt with lang-core from that file and read it: every component it names (including in `## Forms` and `## Interactive Filters`) must be yours or ruled out by `additionalRules`, and your examples and today's date must be in it.
4. In a Compose UI test, set `OpenUIView(program, false, AppLibrary, onError = ...)` for a few hand-written programs; assert the expected text is shown and the last error list is empty. Recipe below.
5. Stream a real reply and check that the root renders before its children arrive, that presses reach `onAction`, and that `onError` ends with an empty list.
6. Press an item's action, then check the next request: it carries the `@ToAssistant` context and the form state, and the model's reply refers to the item pressed.

### Test a view with Robolectric

Local unit tests run Compose under Robolectric, with no emulator:

```kotlin
// app/build.gradle.kts
android {
    testOptions { unitTests.isIncludeAndroidResources = true }
}
dependencies {
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.robolectric:robolectric:4.18.1")
    testImplementation("androidx.test.ext:junit:1.3.0")
    testImplementation("androidx.compose.ui:ui-test-junit4:1.12.1")
    debugImplementation("androidx.compose.ui:ui-test-manifest:1.12.1")   // the activity the rule starts
}
```

Pin the SDK in `app/src/test/resources/robolectric.properties` with `sdk=36`: Robolectric 4.18 has no SDK 37 yet, so a project targeting 37 fails without it.

```kotlin
import androidx.compose.ui.test.junit4.v2.createComposeRule   // ui-test 1.12 deprecates junit4.createComposeRule

@RunWith(AndroidJUnit4::class)
@Config(qualifiers = "w411dp-h1600dp")   // tall: on the small default screen a long form's last button has no size
class RenderTest {
    @get:Rule val rule = createComposeRule()

    @Test fun rendersClean() {
        val reports = mutableListOf<List<OpenUIError>>()
        rule.setContent { OpenUIView(PROGRAM, false, AppLibrary, onError = { reports += it }) }
        rule.waitUntil(5_000) { reports.isNotEmpty() }        // queries and errors arrive asynchronously
        rule.onNodeWithText("Profile").assertExists()
        assertTrue("$reports", reports.last().isEmpty())
    }

    @Test fun pressAndType() {
        val events = mutableListOf<OpenUIActionEvent>()
        rule.setContent { OpenUIView(PROGRAM, false, AppLibrary, onAction = { events += it }) }
        rule.onNodeWithTag("input-name").performTextInput("Ada")   // a testTag set in your component
        rule.onNodeWithText("Go").performClick()
        rule.waitUntil(5_000) { events.isNotEmpty() }
        assertTrue("$events", events.single() is OpenUIActionEvent.ContinueConversation)
    }

    @Test fun survivesRecreation() {
        val tester = StateRestorationTester(rule)
        tester.setContent { OpenUIView(PROGRAM, false, AppLibrary, state = rememberOpenUIState()) }
        rule.onNodeWithTag("input-name").performTextInput("Ada")
        tester.emulateSavedInstanceStateRestore()
        rule.onNodeWithTag("input-name").assertTextContains("Ada")
    }
}
```

- Run a broken program once too and assert it reports errors, so an empty list means something.
- For persisted state, save the JSON from `onStateUpdate`, then show the message again under a new `key(...)` with that JSON as `saved`, and assert the value is back.
- Wait with `rule.waitUntil` for anything a query, tool, or action produces.

## Sources

- [Kotlin SDK README](https://github.com/thesysdev/openui/tree/main/packages/kotlin-lang)
- [Public API](https://github.com/thesysdev/openui/tree/main/packages/kotlin-lang/openui-compose/src/main/kotlin)
- [LibrarySpec and prompt spec](https://github.com/thesysdev/openui/blob/main/spec/prompt.md)
