# UI prototype

Several **structurally different** variants of one screen, switchable in the browser, so the user can pick one or combine parts.

1. **Host it in an existing page** whenever one plausibly fits, including a new section of an existing page: real header, data and density expose problems an empty page hides. Variants render on the same route, selected by a `?variant=` search param; data fetching stays as is. Only when nothing fits, create a throwaway route following the project's routing convention, with `prototype` in its path.
2. **Write 3 variants** (at most 5), exported as `VariantA`, `VariantB`, `VariantC`, using the project's styling system. They must differ in layout, information hierarchy or primary action, not colour or copy. If two come out similar, redo one. Share small pieces (a header), never the layout. Point any mutation at a stub.
3. **Wire a switcher** on the route that renders the selected variant, plus a floating bar at the bottom centre: left arrow, label (`B (Sidebar layout)`), right arrow, wrapping around. Arrows and the `←` `→` keys update the URL param (except while an input, textarea or contenteditable has focus). Make it visually distinct from the page and hidden in production builds. Put it in one shared component.
4. **Show it**: send a screenshot of each variant, labelled. The useful feedback is usually "the header from B with the sidebar from C".
5. **When answered**: fold the winner into the real page or promote it to a real route, rewritten properly; remove the other variants and the switcher from main; the full set goes to the throwaway branch.
