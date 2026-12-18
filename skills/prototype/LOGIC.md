# Logic prototype

One self-contained HTML file that lets anyone, including a non-developer, drive a state model by clicking buttons.

1. **Isolate the logic** in one `<script>` block as a pure module that could be lifted into the real codebase: a reducer `(state, action) => state`, a state machine (when which actions are legal is part of the question), pure functions over a data type, or a class that owns its state. Pick the shape that fits the question. The module never touches the DOM; the page calls into it.
2. **Build the page**: plain HTML, CSS and JS, everything inline, no framework, bundler or server. Every label in domain language. Top to bottom:
   1. Title and the question.
   2. Current state as a readable panel (labelled fields, not raw JSON), re-rendered after every click, highlighting what changed.
   3. One button per action, always available.
   4. Scenarios, one per tab: a plain description of the situation and what to watch, then its steps as buttons. Starting a scenario resets the state. Cover the happy path, a tricky edge case and an attempt at something that should be illegal.

   Clean typography, one accent colour, no animations.
3. **Send the file** to the user. The useful feedback is "that shouldn't be possible" or "I assumed X": bugs in the idea. Add actions or scenarios on request.
4. **When answered**, the pure module moves into the real code; the HTML file goes to the throwaway branch.
