# Render OpenUI in a SwiftUI app (iOS, macOS)

Use this when the app is native Swift: an Xcode project or a `Package.swift`. The `OpenUI` Swift package parses OpenUI Lang while it streams and renders it with the app's own SwiftUI views. It follows `@openuidev/react-lang` 1.3. It ships no components, no chat UI, and no prompt builder: the app defines the library, the backend builds the prompt from the library's exported spec with `@openuidev/lang-core`, and the app streams each assistant message into an `OpenUIView`.

Requirements: iOS 17 or macOS 14, Xcode 27 or later (Swift 6.4).

## Before acting

1. Read `Package.swift` or the Xcode project's package list, and `Package.resolved`. Note the OpenUI version.
2. Read the checked-out package source, which wins over this guide: `packages/swift-lang/README.md` and `packages/swift-lang/Sources/OpenUI/API/` in `.build/checkouts/openui/` (SwiftPM) or `~/Library/Developer/Xcode/DerivedData/<App>-*/SourcePackages/checkouts/openui/` (Xcode). If they disagree with this guide, follow the code and tell the user.
3. Use only public API. Never `@testable import OpenUI` in app code.

## 1. Install

```swift
// Package.swift
dependencies: [.package(url: "https://github.com/thesysdev/openui", from: "1.3.0")],
// target dependencies:
.product(name: "OpenUI", package: "openui"),
```

In Xcode: File > Add Package Dependencies, enter the URL, pick Up to Next Major from `1.3.0`, and add `OpenUI` to the app target.

- **Macros:** the first build asks to trust the `OpenUIMacros` plugin (Xcode: Trust & Enable). `xcodebuild` needs `-skipMacroValidation`; `swift build` and `swift test` need nothing.
- **iOS build of a package:** `swift build` builds for macOS. Check iOS with `xcodebuild -scheme <Package> -destination 'generic/platform=iOS Simulator' -skipMacroValidation build`.
- `import OpenUI` re-exports the `OpenUILang` types an app uses (`OpenUIError`), so one import is enough.
- The `OpenUILang` product is the parser alone (Foundation only). Link it only for a non-SwiftUI client or to validate programs in tests.

## 2. Define the library

A component is a SwiftUI view with `@OpenUIComponent`. Its stored properties are the props, in declaration order. The type's `///` summary is the prompt text, printed after the signature.

Property `///` comments are not in the prompt (they go into the spec's JSON schema only), and neither are a tool's argument comments. Put what the model must know in the type's summary ("from and to are airport codes such as DEL") or in `additionalRules` (section 7).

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

- A root that mixes kinds (text, cards, a form) takes `OpenUIChildren`. A typed list (`var flights: [FlightCard]`) takes those components only; the model passes the list itself (`Screen("Flights", list)`).
- **Models:** `@OpenUIModel struct Series { ... }` is named data a parent reads (`Series(name: string, values: number[])`). Register it like a component; it renders nothing.
- **Inline objects:** `@OpenUIModel(.inline) struct ImageRef { ... }` prints `{src: string, alt?: string}` where it is used and is not registered. Its memberwise initializer is internal: for another module (a test target), add `public init(...)` in an extension, not inside the struct.
- **Unions:** `@OpenUIModel enum Leading { case text(String); case image(ImageRef); case card(FlightCard) }` prints `string | {...} | FlightCard`. A value decodes as the first case that fits; render it with `switch`. Give each case a distinct shape. A case cannot take `@OpenUIName`; rename the case's type instead.
- **Names:** `@OpenUIName("x")` sets the name the model sees, on a component, model, function, action, tool, or property (`@OpenUIName("body") var bodyText: String`). A named union, choice, or inline type prints by name only, so describe its cases in the component's summary, or leave it unnamed so the prompt prints them inline.
- **Rendering nothing:** return `OpenUIEmpty()`.
- **Values:** `OpenUIValue` reads with `stringValue`, `numberValue`, `boolValue`, `arrayValue`, `value[key: "name"]`, and `decode(T.self)`.
- Not props: `@State`, `@Environment` and other wrapped properties, computed properties, `static`, and `let` constants with a value. Keyword names take backticks: `` var `default`: String ``.
- Optional props are `nil` until they arrive, and strings grow while streaming. A component renders once its required props have arrived, so make a prop optional when the view should show before it is written.

### Models and unions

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

The prompt lists `Series(name: string, values: number[])`, `LineChart(labels: string[], series: Series[])`, and `ListRow(leading: string | {src: string, alt?: string} | FlightCard, title: string)`.

- A named model may hold components and `OpenUIChildren`; an inline object may not. A model cannot be the root, or a tool's or action's data (use inline objects there).
- A component or named model may hold itself (`var replies: [Comment]`); an inline object or a union may not.
- A union case may be a children list (`case nodes([Node])` prints `string | Node[]`). Components cannot be record values.
- Existing `Codable` structs can take `@OpenUIModel(.inline)`. A struct from another package needs a local mirror.

### Children

`var content: OpenUIChildren` is a view and a collection:

```swift
VStack { content }                                         // draw all
ForEach(content.indices, id: \.self) { i in
    if case .child(let child) = content[i], let tab = child.component(TabItem.self) {
        Text(tab.label)                                    // read a child's typed props
    }
}
```

- `child.typeName` names the component. `child.component(T.self)` is the child as its typed struct, or nil.
- `OpenUIRender(value)` renders any `OpenUIValue`.
- Iterate children by index; never key them by a prop.

## 3. Actions

Call an `OpenUIActionPlan?` from the control: `onBook?()`. For a press that validates its form or carries a list item, use the trigger:

```swift
@Environment(\.openUITrigger) private var trigger
@Environment(\.openUIIsStreaming) private var isStreaming

Button(label) { trigger(label, action, validateForm: true) }.disabled(isStreaming)
```

- With no action, the trigger sends `label` as the next message.
- `itemContext: .record([("itemIndex", .number(Double(i)))])` adds `Selected item: <JSON>` to the plan's `@ToAssistant` steps.
- Presses also run while the message streams; disable controls with `openUIIsStreaming`.

A **library action** is a struct whose properties are its params:

```swift
/// Copy text to the clipboard.
@OpenUIAction
struct CopyToClipboard { var text: String }
```

Handle actions on the view. A typed handler consumes its action; everything else reaches the general handler:

```swift
@Environment(\.openURL) private var openURL

OpenUIView(message.text, isStreaming: message.isStreaming, state: $message.state)
    .openUILibrary(AppLibrary.library)
    .onOpenUIAction(CopyToClipboard.self) { copy in
        #if os(iOS)
        UIPasteboard.general.string = copy.text
        #else
        NSPasteboard.general.clearContents()
        NSPasteboard.general.setString(copy.text, forType: .string)
        #endif
    }
    .onOpenUIAction { (event: OpenUIActionEvent) in
        switch event {
        case .continueConversation(let text, let context, _):
            chat.send(userTurn(text, context, event.formState))
        case .openURL(let url, _):                    // @OpenUrl and tapped markdown links
            if isTrusted(url) { openURL(url) }
        case .custom(let name, let params, _):
            log(name, params.jsonString)
        }
    }
```

- `@OpenUrl` steps and tapped markdown links arrive as `.openURL` (http and https only). The SDK never opens a link; check the URL, then open it.
- `.continueConversation` carries the message, the `@ToAssistant` context (`OpenUIValue?`), and, for a form press, `formName` and `formState` (`OpenUIState?`). The context is the only record of which item was pressed, so send it with the next user turn:

```swift
func userTurn(_ text: String, _ context: OpenUIValue?, _ formState: OpenUIState?) -> String {
    var turn = text
    if let context { turn += "\nContext: \(context.jsonString)" }
    if let formState, !formState.keys.isEmpty { turn += "\nForm state: \(formState.json)" }
    return turn
}
```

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

- Rules: `required`, `email`, `url`, `numeric`, `min`, `max`, `minLength`, `maxLength`, `pattern`.
- Call `field.focusChanged(_:)` from a `@FocusState` change (it validates on blur). A picker calls `field.validate()` after each pick and needs a `nil` tag for an optional value.
- A form wraps its children in `OpenUIForm(name) { form in ... }`; `form.submit(label, action)` validates its fields, then runs the action.
- Fields in lazy containers (`List`, `LazyVStack`, paged `TabView`) are not validated until rendered; keep form fields out of them.
- Two-way values outside forms: `@OpenUIBinding var count: Int`, rendered with `Stepper("\(count)", value: $count.binding)`.

SwiftUI owns the names `Form` and `Button`, so name the Swift types differently and give the model those names with `@OpenUIName`:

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

The model writes `root = Form("booking", [EmailField("email", {required: true, email: true}), Button("Book", Action([@ToAssistant("Book it")]))])`. A press validates the fields, then reaches `.onOpenUIAction` as `.continueConversation` with `formName` `"booking"` and the fields in `formState`.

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

- Leave out `returns:` for a tool with no result. Tool arguments and results are `@OpenUIModel(.inline)` types.
- Handlers run on the main actor, behind the app's own authentication. A handler that throws reports `tool-error`. Once any handler is attached, a tool nothing handles reports `tool-not-found`; with none attached, queries keep their defaults and report nothing. Attach the handlers on every message view.
- A dynamic set (an MCP server's) is `.openUITools(provider)` with an `OpenUIToolProvider`, or `OpenUITools(["name": { args in ... }])`.
- Queries run after the stream ends; while streaming they read null.

## 6. Assemble the library

```swift
enum AppLibrary {
    static let library = OpenUILibrary(
        root: Screen.self,
        components: [Screen.self, FlightCard.self, SeatPicker.self, EmailField.self, AppForm.self, AppButton.self],
        componentGroups: [OpenUIGroup("Travel", [Screen.self, FlightCard.self], notes: ["- Show each result as a FlightCard."])],
        functions: [FormatPrice.self],
        actions: [CopyToClipboard.self],
        tools: [SearchFlights.self])
}
```

- Build it once (`static let`). List order is prompt order. Register every component and named model the prompt may use.
- An invalid definition stops the app with `preconditionFailure("OpenUILibrary: <reason>")`: a duplicate, a prop naming an unregistered type, a root not in `components`, or a name clashing with a built-in. `try OpenUILibrary.validated(...)` throws instead, for tests.
- `library.extend(components:...)` adds to a library and keeps its root.

## 7. Export the spec and build the prompt on the backend

Keep `library.specJSON` in a committed file with one unit test. `OpenUI.checkSpec` writes `openui-spec.json` next to the test file on the first run, then fails the test whenever the library no longer matches the file, so CI catches a stale spec. Pass `at:` for another path (the backend's folder):

```swift
import OpenUI
import XCTest
@testable import App   // or a plain import when AppLibrary is public

final class OpenUISpecTests: XCTestCase {
    @MainActor func testSpec() throws {
        try OpenUI.checkSpec(AppLibrary.library)
    }
}
```

After changing a component, rewrite the file and commit it. `xcodebuild` passes only `TEST_RUNNER_`-prefixed variables to the simulator:

```sh
TEST_RUNNER_OPENUI_UPDATE_SPEC=1 xcodebuild test -scheme App \
  -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:AppTests/OpenUISpecTests
OPENUI_UPDATE_SPEC=1 swift test --filter OpenUISpecTests   # a Swift package
```

The spec is lang-core's `LibrarySpec` plus `tools`. The backend builds the prompt with `@openuidev/lang-core`:

```ts
import { readFileSync } from "node:fs";
import { generateSystemPrompt } from "@openuidev/lang-core";

const spec = JSON.parse(readFileSync("openui-spec.json", "utf8"));
const today = new Date().toISOString().slice(0, 10);
const systemPrompt = generateSystemPrompt({
  library: spec,
  promptOptions: {
    tools: spec.tools ?? [],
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

Always pass examples and `additionalRules`:

- **Examples** (`toolExamples` or `examples`) use your own components, positional arguments in declaration order, and your tool names. The model copies literal values from them, so keep the data obviously sample data.
- **The forms rule.** With tools present, the prompt adds `## Interactive Filters` and `## Forms` sections written with react-ui's `FormControl`, `Input`, `Select`, `SelectItem`, and `TextContent`, whatever the library defines. Keep the `additionalRules` line above and name your own field components in it.
- **Bindings without tools:** a library with `@OpenUIBinding` props and no tools needs `bindings: true` in `promptOptions`, and an example with a `$variable` declaration.
- **The Action section's examples use `Button(...)`.** If your button has another name, show your own control with an action in the examples and name it in `additionalRules`.
- **Today's date**, so the model resolves "tomorrow". Build the prompt per request.
- **Domain hints** (airport codes, units, ID formats) go in a component summary or in `additionalRules`.
- Read the generated prompt once: every component it names must exist in your library.

A backend route that streams the reply to the app as SSE `data: {"delta": ...}` frames, through Gateway. Send the full prompt as built above, not `generateSystemPrompt({ cloud: true, ... })`, which drops the tools and `toolExamples`:

```ts
import OpenAI from "openai";

const gateway = new OpenAI({ apiKey: process.env.THESYS_API_KEY, baseURL: "https://api.thesys.dev/v1/embed" });

export async function POST(req: Request) {
  const { messages } = await req.json();   // prior turns: assistant turns as their OpenUI Lang, presses as user turns
  const stream = await gateway.chat.completions.create({
    model: "openai/gpt-6.2-sol",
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
- See [gateway.md](gateway.md) for models, BYOK, and conversation storage. Keep API keys on the backend.
- Stream pure OpenUI Lang to the app: no prose, no code fences. If the backend runs its own tools, hold back a round's text until it ends without a tool call.
- After a library change, update the spec with `OPENUI_UPDATE_SPEC=1` and commit it; the spec test fails until you do.

## 8. Render a streamed message

One `OpenUIView` per assistant message. Pass the whole text so far on every chunk, and `isStreaming: false` when the reply ends. The app owns the transport:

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
                message.text += delta
            }
        }
    } catch {
        chat.fail(message, error)
    }
}

@MainActor @Observable final class ChatMessage: Identifiable {
    let id = UUID()
    var text = ""
    var isStreaming = true
    var state = OpenUIState([:])
}

struct AssistantMessage: View {
    @Bindable var message: ChatMessage
    let chat: ChatModel                    // the app's own chat model
    var body: some View {
        OpenUIView(message.text, isStreaming: message.isStreaming, state: $message.state)
            .openUILibrary(AppLibrary.library)
            .onOpenUIAction { chat.handle($0) }
            .onOpenUIError { errors in chat.report(errors, for: message.id) }
    }
}
```

- While streaming, controls are disabled, queries wait, and errors are held back. `isStreaming: false` runs queries and publishes errors.
- The modifiers are environment values: set them on each message or once on a container. Set `onOpenUIError` on each message, since each message reports its own errors.
- Pass the text straight in, not through `.onChange`.

### Loading and failure UI

A trailing closure wraps the message with the app's own query UI:

```swift
OpenUIView(message.text, isStreaming: message.isStreaming) { scope in
    if !scope.query.errors.isEmpty {
        Button(scope.query.isRetrying ? "Retrying" : "Retry") { scope.query.retry() }
            .disabled(scope.query.isLoading)
    }
    scope.content
}
```

`scope.content` is dimmed while a query loads and hidden after one fails. `scope.defaultContent` is the default view. Inside a component, `@Environment(\.openUIQuery)` and `\.openUIQueryLoading` give the same state.

### Saved state

`state:` is the message's state. Every user change writes it; setting it restores it.

- Keep one `OpenUIState` per message, in the message model. An empty state is `OpenUIState([:])`.
- Persist `state.json` (a `String`); restore with `try OpenUIState(json:)`. `$` keys are `$variables`, other keys are forms: `{"$priority": "normal", "booking": {"email": {"value": "a@example.com"}}}`.
- To save on every change, give `state:` a `Binding` whose setter persists: `Binding(get: { message.state }, set: { message.state = $0; store.save($0.json, for: message.id) })`.

### Errors

`.onOpenUIError { errors in ... }` receives the current `[OpenUIError]` after the stream ends and whenever the list changes; an empty list clears it. Each error has `code` (`unknown-component`, `missing-required`, `type-mismatch`, `tool-error`, `tool-not-found`, `size-limit`, …), `message`, `hint`, `statementId`, `component`, `path`, and `source`. Send them to the model to repair the reply, or log them. `error.code.rawValue` is the wire code (`type-mismatch`); `error.code` alone prints the case name (`typeMismatch`):

```swift
.onOpenUIError { errors in
    for error in errors {
        log("\(error.code.rawValue) \(error.statementId ?? "-"): \(error.message)", error.hint ?? "")
    }
}
```

### Validate programs without a view

The `OpenUILang` product parses a program against the spec, for tests and server-side checks:

```swift
import OpenUILang

let library = try Library(json: LangText(AppLibrary.library.specJSON))
var stream = library.stream()
_ = stream.push(LangText(program))   // program: String
let result = stream.finish()
XCTAssertTrue(result.meta.errors.isEmpty, "\(result.meta.errors)")
XCTAssertNotNil(result.root)
```

## Diagnostics and what to write instead

The macros reject what the model cannot write, and name the fix:

| You wrote | Write instead |
| --- | --- |
| `var onTap: () -> Void` | `var onTap: OpenUIActionPlan?`, called as `onTap?()` |
| `@Binding var value: String` | `@OpenUIBinding var value: String` |
| `@ViewBuilder var content`, a generic `Content: View`, `AnyView` | `var content: OpenUIChildren` |
| `Date`, `URL`, `Image`, `Character` | `String` (an ISO date, a URL checked before use, a URL or symbol name) |
| `Color`, `Font` | an `OpenUIChoice` enum of names, mapped in `body` |
| a tuple | an `@OpenUIModel(.inline)` struct |
| `var gap: Double = Self.spacing`, `= Double.pi`, `= UUID().uuidString` | a literal (`= 8`) or an implicit member (`= .pi`, `= .large`), or `Double?` defaulted in `body` |
| `var title = "x"` | `var title: String = "x"` (a prop needs its type written; `let title = "x"` is a constant, not a prop) |
| `private var title: String` | drop `private` |
| `@OpenUIComponent` on a non-View struct or an enum | `@OpenUIModel` |
| `@OpenUIModel` on a View | `@OpenUIComponent` |
| `@OpenUIBinding var x: Int = 1` | `@OpenUIBinding var x: Int? = 1`, or drop the value |
| an inline object or union that holds itself | an inline object: drop `.inline` (a named model is referred to by name); a union: hold a component or a named model that holds it |
| `@OpenUITool(returns: [Flight])` | `@OpenUITool(returns: [Flight].self)` |
| `async` `callAsFunction()` on a function | a synchronous, `nonisolated` one; use a tool for async work |
| `extension Money: OpenUIPropValue` | `@OpenUIModel(.inline)`, an `@OpenUIModel enum`, or an `OpenUIChoice` enum |

## Common mistakes

- **A lone component where a list is declared.** `Screen("Flights", FlightCard(...))` is a `type-mismatch` and nothing renders. Fix the summary or an example so the model writes `[FlightCard(...)]`; do not loosen the prop to `OpenUIValue`.
- **Keying children by content.** Use index identity (`ForEach(x.indices, id: \.self)`).
- **Renaming a property.** The Swift name is the wire name; keep the old one with `@OpenUIName("old")`. Add props at the end only; stored messages are positional.
- **Main-actor default isolation** (new Xcode 27 targets): write `nonisolated` on a function's `callAsFunction()`.
- **Streaming wrong.** Passing only the delta, reusing one `OpenUIView` for several messages, or never sending `isStreaming: false` (queries never run, errors never arrive).
- **A tool with a handler but not in `tools:`.** It is not in the spec, so the model never calls it.
- **Stale spec.** Blank renders and `unknown-component` usually mean the backend's spec is older than the app's library.

## Verify

1. `swift build` (or an Xcode build) succeeds with no macro errors.
2. The spec test writes `openui-spec.json`; check its names, prop order, required props, root, and tools.
3. Build the prompt with lang-core from that file and read it: every component it names must be yours or ruled out by `additionalRules`, and it contains your examples and today's date.
4. In a test, host `OpenUIView(program, isStreaming: false)` with the library for a few hand-written programs, and assert `onOpenUIError` reports nothing (it fires with `[]` for a clean program). Recipe below.
5. Stream a real reply: the root renders before its children arrive, presses reach `onOpenUIAction`, and `onOpenUIError` ends with an empty list.
6. Press an item's action, then check the next request carries the `@ToAssistant` context and the form state.

### Test a view under `swift test`

On macOS, `swift test` can host a view in a real window and run `onAppear`, `.task`, and queries while the test spins the run loop. The accessibility tree of an `NSHostingView` is empty there, so assert through callbacks and test-only components:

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

- Run a broken program once too (`root = Screen("x", [Nope()])`) and assert it reports errors.
- **Pressing and typing:** add test-only components with `AppLibrary.library.extend(components: [AutoPress.self, AutoType.self])` and put them in the program:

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

  Then assert on what `.onOpenUIAction`, the tool handlers, and the `state:` binding received.
- An iOS UI test (XCUITest in an app target) can find text and tap; use it when the app already has one.

## Sources

- [Swift package README](https://github.com/thesysdev/openui/tree/main/packages/swift-lang)
- [Public API](https://github.com/thesysdev/openui/tree/main/packages/swift-lang/Sources/OpenUI/API)
- [LibrarySpec and prompt spec](https://github.com/thesysdev/openui/blob/main/spec/prompt.md)
