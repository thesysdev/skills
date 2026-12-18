# Render OpenUI in a Jetpack Compose app (Android)

Use this when the app is native Android with Jetpack Compose. The OpenUI Kotlin SDK parses OpenUI Lang while it streams and renders it with the app's own composables. It ships no components, theme, chat UI, or prompt builder: the app defines the library, the backend builds the prompt from the library's exported spec with `@openuidev/lang-core`, and the app streams each assistant message into an `OpenUIView`.

## Before acting

1. Read `settings.gradle.kts`, the app module's `build.gradle.kts`, and the version catalog. Note the OpenUI plugin, Kotlin, Compose, and AGP versions.
2. The SDK source wins over this guide: `packages/kotlin-lang/README.md` and `openui-compose/src/main/kotlin/**/api/` in https://github.com/thesysdev/openui. If they disagree, follow the code and tell the user.
3. Use only public API. Never opt in to `@OpenUIInternalApi`, and never build `OpenUIComponentDefinition` by hand.

## 1. Install

| Artifact | What |
| --- | --- |
| `com.openui:openui-compose` | The Compose runtime: rendering, state, queries, actions, forms |
| `com.openui:openui-ksp` | The KSP processor (build time only) |
| `com.openui:openui-lang` | The parser; `openui-compose` brings it in |
| plugin `com.openui` | Adds the runtime, KSP, and the processor; registers `openuiExportSpec` |

All are on Maven Central. Add `mavenCentral()` to the plugin repositories:

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
        google()
    }
}
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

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
    id("com.openui") version "1.3.0"
}
openui {
    library = "AppLibrary"                                  // the library openuiExportSpec writes
    specFile = rootProject.file("backend/openui-spec.json") // where it writes the spec
}
```

- Packages: `com.openui.annotations` (annotations), `com.openui.compose` (runtime), `com.openui.lang` (value types `OpenUIValue`, `OpenUIObject`, `OpenUIError`, `OpenUIErrorCode`).
- With the plugin, add no KSP plugin and no `openui-compose` or `openui-ksp` dependency. Without it, apply KSP 2.3.14 and add `implementation("com.openui:openui-compose:1.3.0")`, `ksp("com.openui:openui-ksp:1.3.0")`, and `ksp("org.jetbrains.kotlin:kotlin-compiler-embeddable:2.4.21")` (your Kotlin version).
- Tested versions: Gradle 9.8.2 on JDK 17+, AGP 9.5.3, Kotlin and the Compose compiler 2.4.21, KSP 2.3.14, AndroidX Compose 1.12.1 or 1.13.1, compileSdk 37, minSdk 26, Java 17 bytecode. Compose 1.13.1 needs compileSdk 37.1: `compileSdk { version = release(37) { minorApiLevel = 1 } }`.
- AGP 9 compiles Kotlin itself: apply no `org.jetbrains.kotlin.android` plugin. Move an AGP 8 project to AGP 9.5.3.

## 2. Define the library

Annotate declarations; the processor generates one value for each, which you register.

| You write | Generated | The model writes |
| --- | --- | --- |
| `@OpenUIComponent @Composable fun FlightCard(...)` | `FlightCardComponent` | `FlightCard("LHR", ...)` |
| `@OpenUIModel data class Series(...)` | `SeriesModel` | `Series("a", [1])` |
| `@OpenUIAction data class CopyToClipboard(...)` | `CopyToClipboardAction` | `@CopyToClipboard("x")` |
| `@OpenUIFunction fun formatPrice(...): String` | `FormatPriceFunction` | `@FormatPrice(9.5, "EUR")` |
| `@OpenUITool data class SearchFlights(...)` | `SearchFlightsTool` | `Query("search_flights", {...}, [])` |
| the Gradle module `:app` | `AppOpenUI`: all of the above | |

Generated names stay red in the IDE until the first build.

A component's parameters, in order, are its props; `modifier: Modifier` is the only non-prop parameter. The KDoc summary (first paragraph) is the description the model reads. `@param` and `@property` text goes into the spec's JSON schema, not the prompt: put what the model must know ("from and to are airport codes such as DEL") in the summary or in `additionalRules` (section 7). Put each `@param` on its own line, or its text joins the summary.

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

| Kotlin | The model sees |
| --- | --- |
| `String`, `Boolean`, `Int`, `Long`, `Double` | `string`, `boolean`, `number` |
| `x: T? = null`, `x: T = <constant>` | `x?: T` |
| `enum class Cabin { economy, business }` | `"economy" \| "business"` (entry names) |
| `List<T>`, `Map<String, T>` | `T[]`, `Record<string, T>` |
| plain `data class ImageRef(val src: String, val alt: String? = null)` | `{src: string, alt?: string}` |
| `List<FlightCardComponent>`, `List<Series>` | `FlightCard[]`, `Series[]` (those only) |
| `OpenUIChildren`, `OpenUIValue` | `any[]`, `any` |
| `OpenUIActionPlan? = null`, `OpenUIBinding<Int>`, `OpenUIRules? = null` | `ActionExpression`, `$binding<number>`, a rules object |
| a `sealed interface` | a union, cases in declaration order |

- A root that mixes kinds takes `OpenUIChildren`. A typed list (`flights: List<FlightCardComponent>`) takes only that component, and the model must pass a list (`Screen("Flights", [card])`), never a lone component.
- Defaults must be literals, enum entries, `null`, `emptyList()` or `listOf(...)` of literals, or an empty map. Otherwise write `= null` and default in the body.
- The Kotlin name is the wire name. To rename a parameter, keep the old wire name with `@OpenUIName("old")`. Add props at the end only; stored messages are positional.
- `@OpenUIName("x")` sets the name the model sees on a component, model, action, function, tool, parameter, or enum entry (`@OpenUIName("premium-economy") premiumEconomy`). On an enum, sealed interface, or data class, the prompt then prints only the name, so describe the cases in the component's summary.
- A component whose required prop is missing renders nothing. Make a prop optional when the view should show before it is written.
- `XComponent` holds the props as typed fields; `invoke()` renders it.
- Previews: `FlightCardComponent.preview("LHR", "CDG")`, `OpenUIBinding.preview(3)`, `OpenUIActionPlan.preview { }`, `OpenUIChildren.preview({ ... })`.

### Models and unions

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

The prompt lists `Series(name: string, values: number[])`, `LineChart(labels: string[], series: Series[])`, and `ListRow(leading: string | {src: string, alt?: string} | FlightCard, title: string)`.

- Register `SeriesModel` with the components. A model renders nothing; its parent reads its fields.
- A union case is a `@JvmInline value class` holding one value (a component handle, a value, or another union), a data class, or a `data object` literal named with `@OpenUIName`, declared inside its `sealed interface`. The first case that fits wins, so order cases from the narrowest: a `String` case before an enum case captures the enum's values.
- A children list in a union is `Kids(val v: List<Node>)`, never `OpenUIChildren`. When every case holds a component, `<Union>.invoke()` is generated.
- Components may go in data class props and nested lists, but not in a map, an object inside a list, or an action, tool, or function param.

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

`child.typeName` names the component; `child.value` is a non-component item. `OpenUIValueContent(value)` renders an `OpenUIValue`. Children are keyed by position; do not re-key them by a prop.

## 3. Actions

Call an `OpenUIActionPlan?` from the control: `onBook?.invoke()`. Its steps (`@ToAssistant`, `@OpenUrl`, `@Set`, `@Reset`, `@Run`, library actions) run in order.

- `LocalOpenUITrigger.current(label, plan, validateForm = true, itemContext)` validates the enclosing form first and, with no plan, sends `label` as the next message. `itemContext` adds `Selected item: <JSON>` to `@ToAssistant` steps.
- Disable controls while streaming with `LocalOpenUIIsStreaming.current`.

A library action is a data class with a handler:

```kotlin
/** Copy text to the clipboard. */
@OpenUIAction data class CopyToClipboard(val text: String)

val appActions: OpenUIActionHandlers = openUIActions { on(CopyToClipboardAction) { clipboard.setText(AnnotatedString(it.text)) } }   // a ClipboardManager
```

A handled action skips `onAction`. Everything else arrives as an `OpenUIActionEvent`:

```kotlin
onAction = { event ->
    when (event) {
        is OpenUIActionEvent.ContinueConversation ->
            vm.send(event.message, event.context?.toJson(), event.formState?.toJson())
        is OpenUIActionEvent.OpenUrl -> if (isTrusted(event.url)) uriHandler.openUri(event.url)
        is OpenUIActionEvent.Custom -> log(event.name, event.params)
    }
}
```

- `ContinueConversation(message, context, formName, formState, item)`: send `message` as the next user turn with `context` and `formState`. `context` is the second argument of `@ToAssistant("Book this flight", {id: f.id})`, the only record of which item was pressed. Write the turn as `message`, then `Context: <context JSON>` and `Form state: <formState JSON>` on their own lines when present.
- The renderer opens no link: open `OpenUrl` (http and https only) in `onAction`.

## 4. Forms

A field takes `name`, `rules: OpenUIRules? = null`, and a binding, and calls `rememberOpenUIField`, which returns an `OpenUIField<T>` (`value`, `error`, `enabled`, `focusChanged(focused)`, `validate()`). Read and write only the field, never the raw binding:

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
- A form wraps its children in `OpenUIForm(name) { ... }`. Inside it, `submit(label, plan)` validates the fields, then runs the plan.
- A two-way value outside a form is `count: OpenUIBinding<Int>`, read and written through `count.value`.

Material owns `Button`, so name the functions differently and give the model the usual names with `@OpenUIName`. The handle follows the function name: register `AppFormComponent` and `AppButtonComponent`.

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

The model writes `root = Form("booking", [EmailField("email", {required: true, email: true}), Button("Book", Action([@ToAssistant("Book it")]))])`. A press validates the fields, then reaches `onAction` as `ContinueConversation` with `formName` `"booking"` and the fields in `formState`.

## 5. Functions and tools

```kotlin
/** Format an amount with its currency code. */
@OpenUIFunction fun formatPrice(amount: Double, currency: String = "EUR"): String = "$currency $amount"

data class Flight(val id: String, val from: String, val to: String, val price: Double)

/** Search flights between two airports. Dates are YYYY-MM-DD. */
@OpenUITool data class SearchFlights(val from: String, val to: String, val date: String? = null) : OpenUITool.Returns<List<Flight>>

val appTools = openUITools { on(SearchFlightsTool) { args -> api.searchFlights(args.from, args.to, args.date) } }
```

- A function is pure, synchronous, and top-level. A throw gives a null result and a `runtime-error`.
- The tool name is the class name in snake_case (`search_flights`) or `@OpenUIName`. `Returns<Unit>` has no result. Argument and result types are plain data classes, not `@OpenUIModel`s.
- Handlers may suspend; a throw reports `tool-error`. Pass `tools` on every message view: with it, an unhandled tool reports `tool-not-found`; without it, queries keep their defaults and nothing is reported.
- `OpenUIToolProvider { name, args -> ... }` plugs in a dynamic source (MCP). `tool("name") { }` handles a tool by name, but that tool is not in the spec.
- Queries run after the stream ends. Use string IDs: numbers lose precision above 2^53.

## 6. Assemble the library

```kotlin
val AppLibrary = OpenUILibrary(
    root = ScreenComponent,
    components = listOf(ScreenComponent, FlightCardComponent, EmailFieldComponent, AppFormComponent, AppButtonComponent),
    componentGroups = listOf(OpenUIGroup("Travel", listOf(ScreenComponent, FlightCardComponent), notes = listOf("- Show each result as a FlightCard."))),
    functions = listOf(FormatPriceFunction),
    actions = listOf(CopyToClipboardAction),
    tools = listOf(SearchFlightsTool),
)
```

- Or everything the module declares, in source order: `OpenUILibrary(AppOpenUI, root = ScreenComponent)`.
- Register generated values only (`FlightCardComponent`, not `::FlightCard`). Build it once, as a top-level `val`.
- A duplicate name, a root not in `components`, or a group naming an unknown component throws `OpenUILibraryException`.
- `baseLibrary.extend(components = ...)` adds to a library and keeps its root.

## 7. Export the spec and build the prompt on the backend

`openuiExportSpec` loads the file that declares `AppLibrary` on the JVM, not on Android: keep `val AppLibrary` in its own file (`AppLibrary.kt`) with no Android-only declarations, or the export fails with `NoClassDefFoundError: android/...`.

```sh
./gradlew openuiExportSpec
```

It writes the file `openui { specFile }` names; without it, `app/build/openui/openui-spec.json`. `-Popenui.specFile=<path>` (relative to the root project) overrides it for one run. `-Popenui.variant=<variant>` picks the Android variant. Export again after every component change. In code, the same JSON is `library.specJson`.

The spec is lang-core's `LibrarySpec` plus `tools`. Build the prompt with `@openuidev/lang-core`:

```ts
import { readFileSync } from "node:fs";
import { generateSystemPrompt } from "@openuidev/lang-core";

const spec = JSON.parse(readFileSync("openui-spec.json", "utf8"));
const today = new Date().toISOString().slice(0, 10);
const systemPrompt = generateSystemPrompt({
  library: spec,
  promptOptions: {
    tools: spec.tools ?? [],
    // Examples in YOUR components, positional arguments in declaration order.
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

- Always pass examples and `additionalRules`. With tools, the prompt's `## Forms` and `## Interactive Filters` sections use react-ui's `FormControl`, `Input`, `Select`, and `Form(name, button, [fields])`; the rule above, naming your own field components, keeps the model off them.
- A library with `OpenUIBinding` props and no tools needs `bindings: true` in `promptOptions`, and an example that declares a `$variable`.
- The prompt's Action examples use `Button(...)`. If your control has another name, show it with an action in an example.
- Build the prompt per request so `Today is` stays current.
- `promptOptions.tools` replaces the spec's tools. To add tools the backend runs, pass `[...(spec.tools ?? []), ...serverTools]`.
- Read the generated prompt once: every component it names must exist in your library.
- Route the model call through Gateway ([gateway.md](gateway.md)) with the prompt above. Gateway takes the same prompt as a direct provider call. Keep API keys on the backend.
- Stream pure OpenUI Lang to the app as SSE `data:` frames: `{"delta": ...}`, then `{"done": true}`, or `{"error": ...}`. Send history with assistant turns as their OpenUI Lang.

## 8. Render a streamed message

One `OpenUIView` per assistant message. Pass the whole text so far on every chunk, and `isStreaming = false` when the reply ends; queries then run and errors are reported. The app owns the transport, for example a ViewModel reading SSE with OkHttp:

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

    fun handle(event: OpenUIActionEvent) = when (event) {
        is OpenUIActionEvent.ContinueConversation -> send(event.message, event.context?.toJson(), event.formState?.toJson())
        is OpenUIActionEvent.OpenUrl -> Unit      // open it in the UI layer after checking the host
        is OpenUIActionEvent.Custom -> Unit
    }
    fun report(id: String, errors: List<OpenUIError>) { /* log, or send to the model to repair the reply */ }
    fun saveState(id: String, json: String) = update(id) { it.copy(savedState = json) }   // and persist it

    private fun update(id: String, change: (ChatMessage) -> ChatMessage) {
        val i = messages.indexOfFirst { it.id == id }
        if (i >= 0) messages[i] = change(messages[i])
    }
}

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
        onStateUpdate = { vm.saveState(message.id, it.toJson()) },
    )
}

LazyColumn { items(messages, key = { it.id }) { AssistantMessage(it, vm) } }
```

Reaching a local backend: the emulator reaches the host at `10.0.2.2`; on a device, run `adb reverse tcp:3000 tcp:3000` and use `localhost`. Declare the `INTERNET` permission. With targetSdk 37, reaching `10.0.2.2` or a LAN address needs the `ACCESS_LOCAL_NETWORK` permission, declared and requested at run time; `adb reverse` with `localhost` avoids it. Allow cleartext HTTP in debug builds only with `app/src/debug/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:usesCleartextTraffic="true" />
</manifest>
```

### Loading and failure UI

The trailing lambda's receiver is `OpenUIViewScope`; `query` is an `OpenUIQueryState` (`isLoading`, `errors`, `isRetrying`, `retry()`):

```kotlin
OpenUIView(message.text, message.isStreaming, AppLibrary) {
    Content()
    if (query.errors.isNotEmpty()) Button(onClick = query::retry) { Text(if (query.isRetrying) "Retrying" else "Retry") }
}
```

`Content()` is dimmed while a query loads and hidden after one fails. `DefaultContent()` is the default: a spinner while loading, defaults after a failure. Inside a component, `LocalOpenUIQuery.current` gives the same state.

### State

- Keep one state per message: `rememberOpenUIState(message.savedState)` inside the message's item, with the `LazyColumn` keyed by message id. It survives recomposition, rotation, and process death.
- Persist the JSON from `onStateUpdate` with the message and pass it back as `saved`. `$` keys are `$variables`, other keys are forms: `{"$plan": "free", "booking": {"email": {"value": "a@example.com"}}}`. Persist a state over 4,096 characters of JSON yourself; it reports `size-limit` and is not put in the Bundle.
- To keep a message's query results while it is scrolled away, keep an `OpenUIState(message.savedState)` per message in the ViewModel, register it with `addCloseable(state)`, `close()` it when the message is removed, and pass it as `state`.
- `state.snapshot` is the current `OpenUIStateSnapshot`; `state.toJson()` is its JSON. `OpenUIStateSnapshot.fromJson(json)` throws `OpenUIException` on JSON that is not an object.

### Errors

`onError(list)` fires after streaming and whenever the list changes; judge by the last call. Each `OpenUIError` has `code`, `message`, `hint`, `source`, `statementId`, `component`, `path`, `toolName`, and `severity`. Log `code.wire` (`type-mismatch`), not `code` (`TypeMismatch`). Send errors to the model to repair the reply, or log them:

```kotlin
onError = { errors ->
    errors.forEach { Log.w("OpenUI", "${it.code.wire} ${it.statementId ?: "-"}: ${it.message} ${it.hint ?: ""}") }
}
```

## Diagnostics and what to write instead

openui-ksp rejects what the model cannot write and points at the declaration. One such error stops generation for the module, so the build also prints many `Unresolved reference: XComponent` errors: fix the first `OpenUI:` error.

| You wrote | Write instead |
| --- | --- |
| `onTap: () -> Unit` | `onTap: OpenUIActionPlan? = null`, called as `onTap?.invoke()` |
| `content: @Composable () -> Unit` | `content: OpenUIChildren`, rendered with `content.forEach { it.Content() }` |
| `Date`, `LocalDate`, `Instant` | `String` (an ISO date), parsed in the body |
| `Color` | `String` (a colour name or hex) or an enum |
| `Pair`, `Triple`, a plain class | a data class |
| a view model, a service, a repository | read it in the body (`viewModel()`) or from a `CompositionLocal` |
| `gap: Dp = 8.dp` | `gap: Double = 8.0`, converted with `.dp` in the body |
| `gap: Double = Spacing.md`, `title: String = "$a b"` | a constant (`= 8.0`), or `= null` and the default in the body |
| `value: OpenUIBinding<Int>? = null`, a binding with a default | `value: OpenUIBinding<Int?>` |
| a union case not declared inside its `sealed interface` | declare it inside |
| a union case that is a plain class | `@JvmInline value class X(val v: T)`, a data class, or a `data object` |
| an object or union that contains itself | take a component handle (`<Name>Component`) |
| an `@OpenUIFunction` that is a member, an extension, or generic | a top-level, non-generic function |
| an `@OpenUIModel` as a tool argument or result (`... has type X, which OpenUI cannot fill`) | a plain data class |
| an Int enum entry without an integer literal | `Low(1)` |
| `openui { library = "X" }` naming a local or nested `val` | a top-level `val` or one in a top-level object |
| `OpenUILibrary(components = listOf(::FlightCard))` (a Kotlin type error) | `FlightCardComponent` |

At run time:

- **A lone component where a list is declared** (`Screen("Flights", FlightCard(...))`) is a `type-mismatch`. Fix the KDoc or an example so the model writes `[FlightCard(...)]`.
- **Model output uses `FormControl`, `Input`, `Select`, or `Form(name, button, [fields])`.** Add the `additionalRules` line and examples from section 7; do not add look-alike components.
- **Blank renders or `unknown-component`.** The backend's spec is older than the app's library: export it again.
- **Nothing renders or queries never run.** Pass the whole text, not the delta; use one `OpenUIView` per message; send `isStreaming = false` at the end.
- **The model never calls a tool.** A tool missing from the library's `tools` is not in the spec.

## Verify

1. `./gradlew :app:assembleDebug` succeeds with no KSP errors.
2. `./gradlew :app:openuiExportSpec` writes the spec; check names, prop order, required props, root, and tools.
3. Build the prompt from that file and read it: every component it names is yours or ruled out by `additionalRules`, and today's date is in it.
4. Render a few hand-written programs in a Robolectric test (below): the expected text shows and the last error list is empty. Run a broken program too and assert it reports errors.
5. Stream a real reply: the root renders before its children arrive, presses reach `onAction`, and `onError` ends with an empty list.
6. Press an item's action: the next request carries the `@ToAssistant` context and the form state.

### Test a view with Robolectric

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
    debugImplementation("androidx.compose.ui:ui-test-manifest:1.12.1")
}
```

Put `sdk=36` in `app/src/test/resources/robolectric.properties`: Robolectric 4.18 has no SDK 37.

```kotlin
import androidx.compose.ui.test.junit4.v2.createComposeRule

@RunWith(AndroidJUnit4::class)
@Config(qualifiers = "w411dp-h1600dp")   // tall, so a long form's last button is laid out
class RenderTest {
    @get:Rule val rule = createComposeRule()

    @Test fun rendersClean() {
        val reports = mutableListOf<List<OpenUIError>>()
        rule.setContent { OpenUIView(PROGRAM, false, AppLibrary, onError = { reports += it }) }
        rule.waitUntil(5_000) { reports.isNotEmpty() }        // errors arrive asynchronously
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

Wait with `rule.waitUntil` for anything a query, tool, or action produces.

## Sources

- [Kotlin SDK README](https://github.com/thesysdev/openui/tree/main/packages/kotlin-lang)
- [Public API](https://github.com/thesysdev/openui/tree/main/packages/kotlin-lang/openui-compose/src/main/kotlin)
- [LibrarySpec and prompt spec](https://github.com/thesysdev/openui/blob/main/spec/prompt.md)
