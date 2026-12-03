# Render OpenUI in a SwiftUI app (iOS, macOS)

Use this when the app is native Swift: an Xcode project or a `Package.swift`. The `OpenUI` Swift package parses OpenUI Lang while it streams and renders it with the app's own SwiftUI views. It follows `@openuidev/react-lang` 1.3; the backend builds the prompt with `@openuidev/lang-core` 1.3 (1.2.0, the release on npm until then, builds the same prompt for the steps here). It ships no components, no chat UI, and no prompt builder: the app defines the library, the backend builds the prompt from the library's exported spec, and the app streams each assistant message into an `OpenUIView`.

Requirements: iOS 17 or macOS 14, Xcode 27 or later (Swift 6.4).

## Before acting

1. Read `Package.swift` or the Xcode project's package list, and `Package.resolved`. Note the OpenUI revision.
2. Read the checked-out package source, which wins over this guide: `packages/swift-lang/README.md` and `packages/swift-lang/Sources/OpenUI/API/` in `.build/checkouts/openui/` (SwiftPM) or `~/Library/Developer/Xcode/DerivedData/<App>-*/SourcePackages/checkouts/openui/` (Xcode). If they disagree with this guide, follow the code and tell the user.
3. Use only public API. Never `@testable import OpenUI` in app code, and never copy runtime internals.

## 1. Install

Add the package from the OpenUI repository and link the `OpenUI` product:

```swift
// Package.swift
dependencies: [.package(url: "https://github.com/thesysdev/openui", from: "0.1.0")],
// target dependencies:
.product(name: "OpenUI", package: "openui"),
```

In Xcode: File > Add Package Dependencies, enter the URL, and add `OpenUI` to the app target.

- **Versions:** the package has no release tag yet, so `from: "0.1.0"` does not resolve until the first release. Until then, clone the repository and add it by path (`.package(path: "../openui")`; the folder name is the package name, so keep it `openui`), or pin a branch or revision (`.package(url: "https://github.com/thesysdev/openui", branch: "main")` or `revision: "<sha>"`), and tell the user. Once `git ls-remote --tags https://github.com/thesysdev/openui` lists a plain `0.1.0` tag, use `from:`.
- **Macros:** the first build asks to trust the `OpenUIMacros` plugin (Xcode: Trust & Enable). A command-line `xcodebuild` needs `-skipMacroValidation` instead; `swift build` and `swift test` need nothing. swift-syntax is used only at build time; none of it ships in the app.
- **iOS build of a package:** `swift build` builds for macOS. Check the iOS build with `xcodebuild -scheme <Package> -destination 'generic/platform=iOS Simulator' -skipMacroValidation build`.
- **New Xcode 27 targets** enable `MemberImportVisibility`. `import OpenUI` re-exports the `OpenUILang` types an app touches (`OpenUIError` and its `code`, `message`, `hint`), so one import is enough. An older revision may still ask for `import OpenUILang` (see Diagnostics).
- **`OpenUILang`** is the parser and headless runtime alone (Foundation only). Link it only for a non-SwiftUI client or for validating programs in tests.

## 2. Define the library

A component is a SwiftUI view with `@OpenUIComponent`. Its stored properties are the props, in declaration order. The type's `///` summary is the prompt text, printed after the signature.

- **Property `///` comments are not in the prompt.** They go into the spec's JSON schema (`description` on each prop), but lang-core's `generateSystemPrompt` prints only `Name(signature) — summary` per component. The same holds for a tool's argument comments: the prompt prints the argument names and types and the tool's summary. Put what the model must know in the type's summary ("from and to are airport codes such as DEL") or in `additionalRules` (section 7). For example, a `/// Departure airport code.` comment on `from` never reaches the model, which may then fill `from` with a value such as "06:10 — Air India".

```swift
import OpenUI
import SwiftUI

enum Cabin: String, OpenUIChoice { case economy, business }

/// One flight result. price is in the currency's major unit.
@OpenUIComponent
struct FlightCard: View {
    var from: String
    var to: String
    var price: Double?
    var cabin: Cabin = .economy
    /// What booking this flight does.
    var onBook: OpenUIActionPlan?
    var body: some View {
        Button("\(from) → \(to)") { onBook?() }
    }
}

/// A screen with a title and any components.
@OpenUIComponent
struct Screen: View {
    var title: String
    var children: OpenUIChildren
    var body: some View {
        VStack(alignment: .leading) {
            Text(title).font(.headline)
            children
        }
    }
}
```

A root that mixes kinds (text, cards, a form) takes `OpenUIChildren`. A typed list such as `var flights: [FlightCard]` takes those components only, and the model must pass the list itself (`Screen("Flights", list)`), not a list inside a list.

The prompt lists `Screen(title: string, children: any[])` and `FlightCard(from: string, to: string, price?: number, cabin?: "economy" | "business", onBook?: ActionExpression)`.

| Swift | The model sees |
| --- | --- |
| `String`, `Bool`, `Int`, `Double` | `string`, `boolean`, `number` (required) |
| `var x: T?` or `var x: T = <literal>` | `x?: T` (the literal is the schema default) |
| `enum E: String, OpenUIChoice` (or `Int`) | the raw values, `"a" \| "b"` |
| `[T]`, `[String: T]` | `T[]`, `Record<string, T>` |
| `var card: FlightCard?` | `card?: FlightCard`: that component only |
| `[FlightCard]` | `FlightCard[]`: those components only |
| `OpenUIChildren` | `any[]`: any components and values |
| `OpenUIActionPlan?` | `ActionExpression` |
| `@OpenUIBinding var x: T` | `$binding<T>` |
| `OpenUIValue?` | `any` |

- **Models:** `@OpenUIModel struct Series { var name: String; var values: [Double] }` is named data a parent reads (`Series(name: string, values: number[])`). It is registered like a component and renders nothing.
- **Inline objects:** `@OpenUIModel(.inline) struct ImageRef { var src: String; var alt: String? }` prints `{src: string, alt?: string}` where it is used. Not registered. Its memberwise initializer is internal, so another module (a test target) cannot build one: add `public init(...)` in an extension. An init inside the struct is a macro error.
- **Unions:** `@OpenUIModel enum Leading { case text(String); case image(ImageRef); case card(FlightCard) }` prints `string | {...} | FlightCard`. A value decodes as the first case that fits; render it with `switch`. Two cases of the same shape (two `String` cases, two inline objects with the same required keys) make the second unreachable. A case cannot take `@OpenUIName` (the macro error talks about choices); rename the case's type instead.
- **Records:** `[String: T]` prints `Record<string, T>`. A Swift dictionary does not keep the order the model wrote its keys in; see Common mistakes.
- **Names:** `@OpenUIName("x")` sets the name the model sees, on a component, model, function, action, tool, or property: `@OpenUIName("body") var bodyText: String`. On a union, choice, or inline type it prints by name only: its cases sit once in the spec's `$defs`, which the prompt does not print. Describe the cases in the component's summary then, or leave the type unnamed so the prompt prints them inline.
- **Rendering nothing:** return `OpenUIEmpty()`.
- **Values:** `OpenUIValue` reads with `stringValue`, `numberValue`, `boolValue`, `arrayValue`, `value[key: "name"]`, and `decode(T.self)`.

Not props: `@State`, `@Environment`, and other wrapped properties, computed properties, `static`, and `let` constants with a value.

- **Optional props** are `nil` until they arrive; strings grow while streaming. A component renders once its required props have arrived, so make a prop optional when the view should show before it is written.
- **Wrong runtime values** (from a `$variable` or a tool) read as nil. Keyword names work with backticks: `` var `default`: String ``.

### Models and unions, complete

```swift
/// One series of a chart. values align with the chart's labels.
@OpenUIModel
struct Series {
    var name: String
    var values: [Double]
}

/// A line chart. labels are the x-axis categories, in order.
@OpenUIComponent
struct LineChart: View {
    var labels: [String]
    var series: [Series]
    var body: some View {
        Chart {                      // import Charts
            ForEach(series.indices, id: \.self) { s in
                ForEach(labels.indices, id: \.self) { i in
                    if i < series[s].values.count {
                        LineMark(x: .value("x", labels[i]), y: .value(series[s].name, series[s].values[i]))
                            .foregroundStyle(by: .value("series", series[s].name))
                    }
                }
            }
        }
    }
}

@OpenUIModel(.inline)
struct ImageRef { var src: String; var alt: String? }

/// What leads a row: a text, an image, or a flight.
@OpenUIModel
enum Leading {
    case text(String)
    case image(ImageRef)
    case flight(FlightCard)
}

/// A list row.
@OpenUIComponent
struct ListRow: View {
    var leading: Leading
    var title: String
    var body: some View {
        HStack {
            switch leading {
            case .text(let t): Text(t)
            case .image(let img): AsyncImage(url: URL(string: img.src)).frame(width: 40, height: 40)
            case .flight(let card): card
            }
            Text(title)
        }
    }
}
```

The prompt lists `Series(name: string, values: number[])`, `LineChart(labels: string[], series: Series[])`, and `ListRow(leading: string | {src: string, alt?: string} | FlightCard, title: string)`. With `@OpenUIName("Leading")` on the enum, the prompt prints only `ListRow(leading: Leading, title: string)`: the cases are in the spec, not the prompt, so say them in `ListRow`'s summary (`/// A list row. leading is a text, an image {src, alt?}, or a FlightCard.`).

- A named model may hold components and `OpenUIChildren`; an inline object may not. A model cannot be the root, or a tool's or action's data (use inline objects there).
- A component or named model may hold itself (`var replies: [Comment]`). An inline object or a union may not; the macro says so.
- A union case may be a children list (`case nodes([Node])` prints `string | Node[]`). A one-case enum is its case's type. Components cannot be record values.
- Existing `Codable` structs can take `@OpenUIModel(.inline)`. A struct from another package needs a local mirror.

### Children

`var content: OpenUIChildren` takes any components. It is a view and a collection:

```swift
VStack { content }                                         // draw all
ForEach(content.indices, id: \.self) { i in
    if case .child(let child) = content[i], let tab = child.component(TabItem.self) {
        Text(tab.label)                                    // read a child's typed props
    }
}
```

- `child.typeName` names the component. `child.component(T.self)` is the child as its typed struct, or nil.
- `OpenUIRender(value)` renders any `OpenUIValue` like react-lang's `renderNode`. Tool results shaped like components stay data.
- A child's identity is its position, like a React key. Iterate by index; never key children by a prop.

## 3. Actions

Call an `OpenUIActionPlan?` from the control: `onBook?()`. Steps run in order (`@ToAssistant`, `@OpenUrl`, `@Set`, `@Reset`, `@Run`, library actions); an unknown step is skipped.

For a press that should validate its form or carry a list item, use the trigger:

```swift
@Environment(\.openUITrigger) private var trigger
@Environment(\.openUIIsStreaming) private var isStreaming

Button(label) { trigger(label, action, validateForm: true) }.disabled(isStreaming)
```

- With no action, the trigger continues the conversation with `label`.
- `itemContext: .record([("itemIndex", .number(Double(i)))])` adds `Selected item: <JSON>` to the plan's `@ToAssistant` steps (react-ui `withItemContext`).
- Presses also run while the message streams, as in React. Disable controls with `openUIIsStreaming`.

A **library action** is a struct whose properties are its params:

```swift
/// Copy text to the clipboard.
@OpenUIAction
struct CopyToClipboard { var text: String }
```

Handle events on the view. A typed handler consumes its action; everything else reaches the general handler:

```swift
@Environment(\.openURL) private var openURL

OpenUIView(message.text, isStreaming: message.isStreaming, state: $message.state)
    .openUILibrary(AppLibrary.library)
    .onOpenUIAction(CopyToClipboard.self) { copy in
        #if os(iOS)
        UIPasteboard.general.string = copy.text
        #else
        NSPasteboard.general.clearContents()                // macOS
        NSPasteboard.general.setString(copy.text, forType: .string)
        #endif
    }
    .onOpenUIAction { (event: OpenUIActionEvent) in
        switch event {
        case .continueConversation(let text, let context, _):
            // context: the @ToAssistant context (OpenUIValue?); formState: an OpenUIState?, not an OpenUIValue
            chat.send(text, context: context?.jsonString, formName: event.formName, formState: event.formState?.json)
        case .openURL(let url, _):                    // @OpenUrl and tapped markdown links; url is a URL
            if isTrusted(url) { openURL(url) }
        case .custom(let name, let params, _):
            log(name, params)
        }
    }
```

- **`@OpenUrl` and tapped markdown links reach the app as `.openURL`.** The SDK never opens a link itself, and passes only http and https. Check the URL before opening it.
- **`.continueConversation(message, context, _)`:** send `message` (the same as `humanFriendlyMessage`) as the next user turn, **with `context`** and with `formName` and `formState` when the press came from a form. `context` is the second argument of `@ToAssistant("Book this flight", {id: f.id, airline: f.airline})`: the only record of which item was pressed. Drop it and the model has to guess on the next turn, and may book a different flight. Serialize it with `context?.jsonString`. `formState` is an `OpenUIState?` (`{"form": {"field": {"value": ...}}}`); serialize it with `.json`. `params` is an `OpenUIValue` (`.jsonString`): `{context}` for this case.
- **One way to write the user turn:** `message`, then `Context: <context JSON>` and `Form state: <formState JSON>` on their own lines when present. React's chat sends the same three values (`buildActionUserMessage` in react-ui). The model reads plain text; any clear format works if every turn uses the same one.
- Like react-lang, two fast presses of a button send two events; guard double submits in your `.onOpenUIAction` handler (or your button) if each press costs a model turn.

## 4. Forms

A field is a component with `name`, `rules: OpenUIRules?`, and an `@OpenUIBinding` value, rendered inside `OpenUIFormField`. Read and write the value only through `field`:

```swift
/// Passenger email.
@OpenUIComponent
struct EmailField: View {
    var name: String
    var rules: OpenUIRules?
    @OpenUIBinding var value: String?
    var body: some View {
        OpenUIFormField(name, value: $value, rules: rules) { field in
            TextField("Email", text: Binding(get: { field.value ?? "" }, set: { field.value = $0 }))
                .disabled(!field.enabled)
            if let error = field.error { Text(error).foregroundStyle(.red) }
        }
    }
}
```

- Rules: `required`, `email`, `url`, `numeric`, `min`, `max`, `minLength`, `maxLength`, `pattern`.
- `field.focusChanged(_:)` clears the error on focus and validates on blur; call it from a `@FocusState` change. A picker calls `field.validate()` after each pick.
- A picker over an optional value needs a `nil` tag, or SwiftUI shows it blank until something is picked:

  ```swift
  /// Pick a seat.
  @OpenUIComponent
  struct SeatPicker: View {
      var name: String
      var seats: [String]
      var rules: OpenUIRules?
      @OpenUIBinding var value: String?
      var body: some View {
          OpenUIFormField(name, value: $value, rules: rules) { field in
              Picker("Seat", selection: field.$value) {
                  Text("None").tag(String?.none)
                  ForEach(seats, id: \.self) { Text($0).tag(Optional($0)) }
              }
              .onChange(of: field.value) { field.validate() }
              .disabled(!field.enabled)
              if let error = field.error { Text(error).foregroundStyle(.red) }
          }
      }
  }
  ```
- A form component wraps its children in `OpenUIForm`; `form.submit` validates its fields, then runs the action:

```swift
/// A booking form. Put the fields in fields.
@OpenUIComponent
struct BookingForm: View {
    var name: String
    var fields: OpenUIChildren
    var submitLabel: String = "Book"
    var onSubmit: OpenUIActionPlan?
    var body: some View {
        OpenUIForm(name) { form in
            VStack { fields }
            Button(submitLabel) { form.submit(submitLabel, onSubmit) }
        }
    }
}
```

### A Form and a Button, complete

Most libraries want a generic form and a submit button the model can combine with any fields. SwiftUI owns the names `Form` and `Button`, so name the Swift types differently and give the model the usual names with `@OpenUIName`:

```swift
/// A form. Put its fields and its submit Button in children.
@OpenUIName("Form")
@OpenUIComponent
struct AppForm: View {
    var name: String
    var children: OpenUIChildren
    var body: some View {
        OpenUIForm(name) { _ in
            VStack(alignment: .leading, spacing: 12) { children }
        }
    }
}

/// A button. action runs on press; without one, the label is sent as the next message.
@OpenUIName("Button")
@OpenUIComponent
struct AppButton: View {
    var label: String
    var action: OpenUIActionPlan?
    @Environment(\.openUITrigger) private var trigger
    @Environment(\.openUIIsStreaming) private var isStreaming
    var body: some View {
        Button(label) { trigger(label, action, validateForm: true) }   // validates the enclosing Form first
            .buttonStyle(.borderedProminent)
            .disabled(isStreaming)
    }
}
```

The model writes `root = Form("booking", [EmailField("email", {required: true, email: true}), Button("Book", Action([@ToAssistant("Book it")]))])`. A press validates the form's fields, then reaches `.onOpenUIAction` as `.continueConversation` with `formName` `"booking"` and the fields in `formState`.

- A field registers while its view is alive. Fields SwiftUI has not rendered yet (unshown rows of a `List`, `LazyVStack`, or paged `TabView`) are not validated. Do not put form fields in lazy containers.
- Two-way values outside forms: `@OpenUIBinding var count: Int`, rendered with `Stepper("\(count)", value: $count.binding)`.

## 5. Functions and tools

A **function** is a pure `@Name(...)` call the model can use in expressions. It runs off the main actor:

```swift
/// Format an amount with its currency code.
@OpenUIFunction
struct FormatPrice {
    var amount: Double; var currency: String
    nonisolated func callAsFunction() -> String { "\(currency) \(amount)" }
}
```

A **tool** is what `Query` and `Mutation` call. The type's snake_case name is the tool name (`search_flights`):

```swift
@OpenUIModel(.inline) struct Flight { var id: String; var from: String; var to: String; var price: Double }

/// Search flights between two airports. Dates are YYYY-MM-DD.
@OpenUITool(returns: [Flight].self)
struct SearchFlights { var from: String; var to: String; var date: String? }

OpenUIView(...)
    .openUITool(SearchFlights.self) { args in try await api.searchFlights(args.from, args.to, args.date) }
```

- Leave out `returns:` for a tool with no result. Tool data types (arguments and result) are `@OpenUIModel(.inline)`; a named `@OpenUIModel` is not allowed there. Android spells the same rule as a plain data class.
- Handlers run on the main actor, behind the app's own authentication. A handler that throws reports `tool-error`. With a handler or provider attached, a name nothing handles reports `tool-not-found` when the model calls it. With none attached (react-lang without a `toolProvider`), queries keep their defaults and `onOpenUIError` reports nothing, so attach the handlers on every message view.
- A dynamic set (an MCP server's) is `.openUITools(provider)` with an `OpenUIToolProvider`, or `OpenUITools(["name": { args in ... }])`.
- Queries run after the stream ends; while streaming they read null. Results are cached per message by tool and arguments.
- Use string IDs: JSON numbers lose precision above 2^53.

## 6. Assemble the library

```swift
enum AppLibrary {
    static let library = OpenUILibrary(
        root: Screen.self,
        components: [Screen.self, FlightCard.self, SeatPicker.self, EmailField.self, BookingForm.self,
                     AppForm.self, AppButton.self],
        componentGroups: [OpenUIGroup("Travel", [Screen.self, FlightCard.self], notes: ["- Show each result as a FlightCard."])],
        functions: [FormatPrice.self],
        actions: [CopyToClipboard.self],
        tools: [SearchFlights.self])
}
```

- Build it once (`static let`). List order is prompt order. Register every component and named model the prompt may use.
- An invalid definition stops the app with `preconditionFailure("OpenUILibrary: <reason>")`: a duplicate, a prop naming an unregistered type, a root not in `components`, or a name clashing with a built-in. `try OpenUILibrary.validated(...)` throws instead, for tests and run-time libraries.
- `library.extend(components:componentGroups:functions:actions:tools:)` adds to a library and keeps its root. It never replaces a name.

## 7. Export the spec and build the prompt on the backend

Export `library.specJSON` from a unit test. This writes `openui-spec.json` at the package root (`Tests/<Target>/<File>.swift` is three levels down); point the URL at the backend's folder, or copy the file there, and commit it:

```swift
import OpenUI
import XCTest
@testable import App   // or a plain import when AppLibrary is public

final class SpecExportTests: XCTestCase {
    @MainActor func testExportSpec() throws {
        let root = URL(fileURLWithPath: #filePath)
            .deletingLastPathComponent().deletingLastPathComponent().deletingLastPathComponent()
        try OpenUI.exportSpec(AppLibrary.library, to: root.appendingPathComponent("openui-spec.json"))
    }
}
```

The spec is lang-core's `LibrarySpec` plus `tools` (the library's `@OpenUITool`s as `ToolSpec`s; no key when there are none). The backend builds the prompt with `@openuidev/lang-core`:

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
    // FlightCard(from, to, price?, cabin?, onBook?), Form(name, children), SeatPicker(name, seats, rules?, value?),
    // Button(label, action?).
    toolExamples: [
      `root = Screen("Flights LHR → CDG", [list])
flights = Query("search_flights", {from: "LHR", to: "CDG", date: "2026-01-10"}, [])
list = @Each(flights, "f", FlightCard(f.from, f.to, f.price, "economy", @ToAssistant("Book flight " + f.id, {id: f.id})))`,
      `root = Screen("Book flight BA-304", [card, bookForm])
card = FlightCard("LHR", "CDG", 89)
bookForm = Form("booking", [seat, confirm])
seat = SeatPicker("seat", ["1A", "1B", "2A"], {required: true})
confirm = Button("Confirm booking", @ToAssistant("Confirm booking for BA-304"))`,
    ],
    additionalRules: [
      `Today is ${today}.`,
      "Use ONLY the components listed under Components. FormControl, Input, Select, SelectItem and TextContent do not exist in this app: put fields such as SeatPicker and the submit Button directly in Form's children list, Form(name, [fields..., button]).",
    ],
  },
});
```

**Always pass `toolExamples` (or `examples`) and `additionalRules`.** Here is why:

- **The prompt teaches React components your library lacks.** Whenever tools are present (`toolCalls` and `bindings` default on), `generateSystemPrompt` appends `## Interactive Filters` and `## Forms` sections written with react-ui's `FormControl`, `Input`, `Select`, `SelectItem`, and `Form("contact", submitBtn, [fields])`, and its Mutation rules show `TextContent("Saving...")`, whatever the library defines (lang-core `src/parser/prompt.ts`, `interactiveFiltersSection` and the `if (toolCalls && bindings)` block in `generatePrompt`). With only `tools`, the model writes `Form("booking", submitBtn, [FormControl(..., Input(...)), ...])`, which reports `excess-args` and `type-mismatch` on `Form` and drops the whole form. `toolExamples` does not remove those sections, so pass both the examples and the `additionalRules` line above. Name your own field components in that rule. The code path is shared, so a React app with a custom library that lacks those components gets the same sections.
- `bindings: false` also removes those sections, but it removes `$variables`, `@Set`, and `@Reset` from the prompt too. Use it only for a library with no bindings.
- **A library with `@OpenUIBinding` props and no tools needs `bindings: true` in `promptOptions`.** `bindings` defaults to on only when tools are present, so without tools the prompt never teaches `$note = ""` declarations, `@Set`, or `@Reset`, and the model cannot wire a field to a `$variable`. With no tools, `bindings: true` adds those and the built-in functions, but not the `## Forms` and `## Interactive Filters` sections, which need tools too. Also show a `$variable` declaration in an example.
- **The Action section's examples always use `Button(...)`** when the section is printed (`Button("Ask", @ToAssistant(...))`), whatever the library defines. If your button has another name, or the model should press something else, show your own control with an action in `examples` and name it in `additionalRules`.
- **Today's date.** Without it the model guesses the year and writes a past date such as `date: "2025-07-24"` for "tomorrow". Build the prompt per request (or per day) so the date stays current.
- **Examples teach the real shapes.** Write each example with your own components, positional arguments in declaration order, and your tool names. The model copies literal values from examples (such as the example's price, 89), so keep example data obviously sample data.
- **Domain hints** that would be prop comments (airport codes, units, ID formats) go in the component summary or in `additionalRules`, since prop comments are not printed (section 2).
- Read the generated prompt once (`console.log(systemPrompt)`): every component the prompt names must exist in your library.

A backend route that streams the reply to the app as SSE `data: {"delta": ...}` frames, through Gateway. Send the full prompt as built above, not `generateSystemPrompt({ cloud: true, ... })`: cloud mode sends only `examples`, `preamble`, and `additionalRules`, so the library's tools and the `toolExamples` would be lost. Without cloud mode's config block Gateway has no library to check the reply against, so it routes the request without correcting it; check `onOpenUIError` in the app:

```ts
import OpenAI from "openai";

const gateway = new OpenAI({ apiKey: process.env.THESYS_API_KEY, baseURL: "https://api.thesys.dev/v1/embed" });

export async function POST(req: Request) {
  const { messages } = await req.json();   // prior turns: assistant turns as their OpenUI Lang, presses as user turns
  const stream = await gateway.chat.completions.create({
    model: "openai/gpt-5",
    stream: true,
    messages: [{ role: "system", content: systemPrompt }, ...messages],
  });
  const body = new ReadableStream({
    async start(controller) {
      const send = (o: unknown) => controller.enqueue(new TextEncoder().encode(`data: ${JSON.stringify(o)}\n\n`));
      for await (const chunk of stream) {
        const delta = chunk.choices[0]?.delta?.content;
        if (delta) send({ delta });
      }
      send({ done: true });
      controller.close();
    },
  });
  return new Response(body, { headers: { "Content-Type": "text/event-stream" } });
}
```

- `promptOptions.tools` replaces the spec's tools. To add tools the backend runs, list both: `[...(spec.tools ?? []), ...serverTools]`.
- See [gateway.md](gateway.md) for models, BYOK, and conversation storage. Keep API keys on the backend; the app never holds one.
- Send a press's `context` (its `.jsonString`) and `formState` (its `.json`) with the next user turn, so the model knows which item was pressed and what the user entered.
- Stream pure OpenUI Lang to the app: no prose, no code fences. If the backend runs its own tools, hold back a round's text until it ends without a tool call.
- Re-export the spec whenever the library changes, and fail CI when the committed file differs.

## 8. Render a streamed message

One `OpenUIView` per assistant message. Pass the whole text so far on every chunk, and `isStreaming: false` when the reply ends. The app owns the transport; for example, an SSE endpoint on its backend:

```swift
struct Delta: Decodable { let delta: String? }

@MainActor
func stream(_ message: ChatMessage, request: URLRequest, chat: ChatModel) async {
    defer { message.isStreaming = false }
    do {
        let (bytes, _) = try await URLSession.shared.bytes(for: request)
        for try await line in bytes.lines where line.hasPrefix("data: ") {
            let payload = Data(line.dropFirst(6).utf8)
            if let chunk = try? JSONDecoder().decode(Delta.self, from: payload), let delta = chunk.delta {
                message.text += delta        // the whole text grows; OpenUIView reparses incrementally
            }
        }
    } catch {
        chat.fail(message, error)
    }
}
```

The message model and its view:

```swift
@MainActor @Observable final class ChatMessage: Identifiable {
    let id = UUID()
    var text = ""
    var isStreaming = true
    var state = OpenUIState([:])
}

struct AssistantMessage: View {
    @Bindable var message: ChatMessage
    let chat: ChatModel                    // the app's own chat model: send, handle, report
    var body: some View {
        OpenUIView(message.text, isStreaming: message.isStreaming, state: $message.state)
            .openUILibrary(AppLibrary.library)
            .onOpenUIAction { chat.handle($0) }
            .onOpenUIError { errors in chat.report(errors, for: message.id) }
    }
}
```

- While streaming, controls are disabled, queries wait, and errors are held back. Setting `isStreaming: false` runs queries and publishes errors.
- Text that extends the previous text parses incrementally; other text (an edit, a regeneration) parses afresh and keeps state and query results.
- The modifiers are environment values: write them on each view or once on a container.
- Pass the text straight in, not through `.onChange` (SwiftUI drops repeated `onChange` actions in one frame).

### Loading and failure UI

A trailing closure composes the message with the app's own query UI (react-lang `<Renderer>{children}</Renderer>`):

```swift
OpenUIView(message.text, isStreaming: message.isStreaming) { scope in
    if !scope.query.errors.isEmpty {
        Button(scope.query.isRetrying ? "Retrying" : "Retry") { scope.query.retry() }
            .disabled(scope.query.isLoading)
    }
    scope.content
}
```

`scope.content` is dimmed while a query loads and hidden after one fails. `scope.defaultContent` is the default view: a spinner while loading, defaults after a failure. Inside a component, `@Environment(\.openUIQuery)` and `\.openUIQueryLoading` give the same state.

### Saved state

`state:` is the message's state (react-lang `initialState` + `onStateUpdate`). Every user change writes it; setting it restores it.

- Keep one `OpenUIState` per message, in the message model. One shared state for the whole chat mixes messages.
- An empty state is `OpenUIState([:])` (there is no `OpenUIState()`): `@State private var state = OpenUIState([:])` for a single view, or a property of the message model as above.
- Persist `state.json` (a `String`); restore with `try OpenUIState(json:)`, which throws on invalid JSON or JSON that is not an object. It is a JSON object: `$` keys are `$variables`, other keys are forms, as in `{"$priority": "normal", "booking": {"email": {"value": "a@example.com"}}}`.
- To save on every change, give `state:` a `Binding` whose setter persists: `Binding(get: { message.state }, set: { message.state = $0; store.save($0.json, for: message.id) })`.

### Errors

`.onOpenUIError { errors in ... }` receives the current `[OpenUIError]` after the stream ends and whenever the list changes; an empty list clears it. Each error has `code` (`unknown-component`, `missing-required`, `type-mismatch`, `tool-error`, `tool-not-found`, `size-limit`, …), `message`, `hint`, `statementId`, `component`, `path`, and `source`. Send them to the model to repair the reply, or log them.

`code` is a Swift enum (`OpenUIError.Code`). `print(error.code)` prints the case name (`typeMismatch`); `error.code.rawValue` is the wire code (`type-mismatch`), the one lang-core and React use. `print(error)` and `"\(error)"` print `type-mismatch: <message>`:

```swift
.onOpenUIError { errors in
    for error in errors {
        log("\(error.code.rawValue) \(error.statementId ?? "-"): \(error.message)", error.hint ?? "")
    }
}
```

### Safety limits

Model output is untrusted. Past a limit the view renders what fits and reports `size-limit` or `depth-limit`: 1 MiB of text, 10,000 rendered components and child values per message, nesting 128 deep, 1,000,000 evaluation steps, 20 polling queries (refresh at least 1 s). The limits are fixed.

### Validate programs without a view

The `OpenUILang` product parses a program against the spec, for tests and server-side checks:

```swift
import OpenUILang

let library = try Library(json: LangText(AppLibrary.library.specJSON))
var stream = library.stream()
_ = stream.push(LangText(program))   // program: String; a literal converts by itself
let result = stream.finish()
XCTAssertTrue(result.meta.errors.isEmpty, "\(result.meta.errors)")   // there is no result.errors
XCTAssertNotNil(result.root)
```

## Differences from React

Typed props make the native renderers stricter than react-lang by design:

- A value that fits no union case is a `type-mismatch` and is dropped; react-lang passes it through. A number or boolean given to a union with a `string` case becomes its text (`42` → `"42"`); a function's or action's argument is not converted.
- A wrong child in a typed slot (`[FlightCard]`) is dropped. A lone component in a list slot is a `type-mismatch`.
- A plain list is not an action plan: the action prop reads nil and the press still sends the label.
- A typed binding reads only values of its type; a `$var` holding a string in a number binding reads the empty value.
- A required prop that reads null (a query not run while streaming, a runtime string where a number is required, a throwing function) renders nothing for that component until a value arrives.
- Inline objects keep only their declared keys. Record values of the wrong type are left out. An `Int` prop given 2.6 reads 3 with a `type-mismatch` warning. A typed number list cannot hold null; declare `[Double?]`.
- A typed enum cannot hold a partial value while streaming; it is checked when its text is complete.
- A form with nothing stored submits `{}`, not the page state. A shown literal value is stored and submitted. A form renamed by an edit drops its old entry.
- `onStateUpdate` fires once per field edit (react-lang twice). Declared defaults alone never write the state; once a user change writes it, the saved state holds every `$variable`, declared defaults included (`"$priority": "normal"`), as react-lang's does.
- `mergeStatements` skips an incomplete patch statement (unclosed string or bracket) instead of merging it.
- Plans and fetches stop when the message is replaced or its view is gone; a mutation in flight completes, the steps after it do not run. An off-screen view stays alive; only polling pauses.
- Names are own keys: `constructor` and `__proto__` are ordinary names.
- No `render-error`: views cannot throw. No `mcp-error`. No `prompt()`: the backend builds the prompt.

## Diagnostics and what to write instead

The macros reject what the model cannot write, and name the fix. The common ones:

| You wrote | Write instead |
| --- | --- |
| `var onTap: () -> Void` | `var onTap: OpenUIActionPlan?`, called as `onTap?()` |
| `@Binding var value: String` | `@OpenUIBinding var value: String` |
| `@ViewBuilder var content`, a generic `Content: View`, `AnyView` | `var content: OpenUIChildren` |
| `Date`, `URL`, `Image`, `Character` | `String` (an ISO date, a URL checked before use, a URL or symbol name) |
| `Color`, `Font` | an `OpenUIChoice` enum of names, mapped in `body` |
| a tuple | an `@OpenUIModel(.inline)` struct |
| `var gap: Double = Self.spacing`, `= Double.pi`, `= UUID().uuidString` | a literal (`= 8`) or an implicit member (`= .pi`, `= .large`), or `Double?` defaulted in `body` |
| `let title = "x"`, `var title = "x"` | `var title: String = "x"` (a `let` with a value is a constant, not a prop; a prop needs its type written) |
| `private var title: String` | drop `private` |
| `@OpenUIComponent` on a non-View struct or an enum | `@OpenUIModel` |
| `@OpenUIModel` on a View | `@OpenUIComponent` |
| `@OpenUIBinding var x: Int = 1` | `@OpenUIBinding var x: Int? = 1`, or drop the value |
| an inline object or union that holds itself | a named model (drop `.inline`) or an array |
| `@OpenUITool(returns: [Flight])` | `@OpenUITool(returns: [Flight].self)` |
| `async` `callAsFunction()` on a function | a synchronous, `nonisolated` one; use a tool for async work |
| `extension Money: OpenUIPropValue` (a hand-written conformance) | `@OpenUIModel(.inline)` (an object), `@OpenUIModel enum` (a union), or an `OpenUIChoice` enum; custom conformances are unsupported |
| "property 'code' is not available due to missing import of defining module 'OpenUILang'" (or another `OpenUIError`/`OpenUIValue` member) | an older SDK revision: update the package, or add `import OpenUILang` to that file. Current revisions re-export these from `OpenUI`; the extra import is harmless |

Run-time library mistakes stop the app with `preconditionFailure("OpenUILibrary: <reason>")`; read the reason, or build with `try OpenUILibrary.validated(...)` in a test to see it as an error.

## Common mistakes

- **A lone component where a list is declared.** `Screen("Flights", FlightCard(...))` against `children: any[]` (or a typed `flights: FlightCard[]`) is a `type-mismatch`, and nothing renders. Fix the description or an example so the model writes `[FlightCard(...)]`. Do not loosen the prop to `OpenUIValue`.
- **Keying children by content.** Use index identity (`ForEach(x.indices, id: \.self)`). Keys from props remount children and lose their state while streaming.
- **Non-literal defaults.** `= Self.spacing`, `= Double.pi`, `= UUID().uuidString` are macro errors. Write a literal or an implicit member (`.pi`, `.large`), or an array of them; otherwise make the prop optional and default in `body`.
- **Renaming a property.** The Swift name is the wire name. Keep the old one with `@OpenUIName("old")`. Add props at the end only; stored messages are positional.
- **Ignoring macro diagnostics.** They name the fix: closures become `OpenUIActionPlan?` or `OpenUIChildren`, `@Binding` becomes `@OpenUIBinding`, `Date` and `URL` become `String`.
- **Main-actor default isolation** (new Xcode 27 targets): write `nonisolated` on a function's `callAsFunction()`.
- **Streaming wrong.** Passing only the delta, reusing one `OpenUIView` for several messages, or never sending `isStreaming: false` (queries never run, errors never arrive).
- **A tool with a handler but not in `tools:`.** It is not in the spec, so the model never calls it. A tool in the spec with no handler fails with `tool-not-found` once any handler or provider is attached; with none attached, the query stays empty and nothing is reported.
- **Expecting the SDK to open links.** `@OpenUrl` steps and tapped markdown links both arrive as `.openURL` in `.onOpenUIAction`; the app opens them.
- **Relying on record key order.** `[String: V]` does not keep the order the model wrote. This matters only where order is shown, such as a chart that takes its default series from a record's keys: sort the keys, or declare an array of `@OpenUIModel` rows instead.
- **Conforming your own type to `OpenUIPropValue`.** Unsupported: its requirements are for the macros. Use `@OpenUIModel`, `@OpenUIModel(.inline)`, a generated union, or `OpenUIChoice`.
- **Keying children yourself.** `OpenUIChildren` keys its entries by position internally; there is no public keyed API. Render `content` or iterate `content.indices`.
- **Model output uses `FormControl`, `Input`, `Select`, or `Form(name, button, [fields])`.** lang-core's prompt taught it react-ui's forms (section 7). Add the `additionalRules` line and examples in your components; do not add look-alike components.
- **Sending only `humanFriendlyMessage`.** The `@ToAssistant` context is lost and the next turn does not know which item was pressed. Send `context` with the turn.
- **Hints in prop `///` comments.** They are not in the prompt. Move them into the type's summary or `additionalRules`.
- **No date in the prompt.** Relative dates ("tomorrow") resolve to the model's training year. Add `Today is <date>.` to `additionalRules`.
- **Stale spec.** Blank renders and `unknown-component` usually mean the backend's spec is older than the app's library.

## Verify

1. `swift build` (or an Xcode build) succeeds with no macro errors.
2. The spec export test writes `openui-spec.json`; read its signatures: names, prop order, required props, root, tools.
3. Build the prompt with lang-core from that file and read it: every component it names (including in `## Forms` and `## Interactive Filters`) must be yours or ruled out by `additionalRules`, and your examples and today's date must be in it.
4. In a test, host `OpenUIView(program, isStreaming: false)` with the library for a few hand-written programs, and assert `onOpenUIError` reports nothing (it fires with `[]` for a clean program). Recipe below.
5. Stream a real reply and check that the root renders before its children arrive, that presses reach `onOpenUIAction`, and that `onOpenUIError` ends with an empty list.
6. Press an item's action, then check the next request: it carries the `@ToAssistant` context and the form state, and the model's reply refers to the item pressed.

### Test a view under `swift test`

On macOS, `swift test` can host a view in a real window; SwiftUI runs `onAppear`, `.task`, and queries while the test spins the run loop. The accessibility tree of an `NSHostingView` is empty there, so assert through callbacks and small test-only components, not by finding text:

```swift
import AppKit
import OpenUI
import SwiftUI
import XCTest

@MainActor final class Host {
    let window = NSWindow(contentRect: NSRect(x: 0, y: 0, width: 480, height: 900),
                          styleMask: [.titled], backing: .buffered, defer: false)
    init<V: View>(_ view: V) {
        window.isReleasedWhenClosed = false          // else closing it in tearDown crashes
        let hosting = NSHostingView(rootView: view.frame(width: 480, height: 900))
        hosting.sizingOptions = []                   // a fixed frame: a tall form lays out fully
        window.contentView = hosting
        window.orderFront(nil)
    }
    func close() { window.close() }
}

/// Spins the main run loop until `done` or the timeout; returns `done()`.
@MainActor func spin(timeout: TimeInterval = 5, until done: () -> Bool = { false }) -> Bool {
    let end = Date().addingTimeInterval(timeout)
    while !done() && Date() < end { RunLoop.main.run(until: Date().addingTimeInterval(0.02)) }
    return done()
}

@MainActor final class RenderTests: XCTestCase {
    func testProgramRendersClean() {
        var reports: [[OpenUIError]] = []
        let host = Host(OpenUIView(program, isStreaming: false)
            .openUILibrary(AppLibrary.library)
            .onOpenUIError { reports.append($0) })
        defer { host.close() }
        XCTAssertTrue(spin { !reports.isEmpty })
        _ = spin(timeout: 0.3)                       // let queries and late errors settle
        XCTAssertTrue(reports.allSatisfy(\.isEmpty), "\(reports)")
    }
}
```

- Run a broken program once too (`root = Screen("x", [Nope()])`) and assert it reports errors, so a clean result means something.
- **Pressing and typing.** Add test-only components to a test library (`AppLibrary.library.extend(components: [AutoPress.self, AutoType.self], componentGroups: [], functions: [], actions: [], tools: [])`) and put them in the program. One presses its action when it appears, one types into a bound field:

  ```swift
  /// Test only: presses its action once.
  @OpenUIComponent
  struct AutoPress: View {
      var label: String
      var action: OpenUIActionPlan?
      @Environment(\.openUITrigger) private var trigger
      var body: some View { Text(label).task { trigger(label, action, validateForm: false) } }
  }

  /// Test only: types text into a bound field.
  @OpenUIComponent
  struct AutoType: View {
      var name: String
      var text: String
      @OpenUIBinding var value: String?
      var body: some View {
          OpenUIFormField(name, value: $value, rules: nil) { field in
              Text(field.value ?? "").task { field.value = text }
          }
      }
  }
  ```

  Then assert on what `.onOpenUIAction`, the tool handlers, and the `state:` binding received. For saved state, host a fresh view with the saved JSON and read the value back with a test-only component.
- An iOS UI test (XCUITest in an app target) can find text and tap; use it when the app already has one.

## Sources

- [Swift package README](https://github.com/thesysdev/openui/tree/main/packages/swift-lang)
- [Public API](https://github.com/thesysdev/openui/tree/main/packages/swift-lang/Sources/OpenUI/API)
- [LibrarySpec and prompt spec](https://github.com/thesysdev/openui/blob/main/spec/prompt.md)
