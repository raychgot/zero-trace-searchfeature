  Searchable Menu — Step-by-Step Plan                                           
                  
  Step 1 — Add the search bar (HTML + CSS only)
  Add an <input> field above the menu sections. No JavaScript yet — just verify
  it looks right in the browser. ~5 min.

  Step 2 — Filter cards by name as you type
  Add a small <script> block: listen for input events on the search field, loop
  through all .menu-card elements, and show/hide based on whether the h4 text
  matches. Test by typing "salmon" — only that card should show. ~10 min.

  Step 3 — Also search descriptions
  Extend the filter logic to check the p tag text too, so typing "coconut" finds
   Coconut Panna Cotta and Thai Curry Bowl. One-line change. ~5 min.

  Step 4 — Hide empty section headers
  When all cards in a section are hidden, the section heading (e.g. "Starters")
  still shows. Add logic to hide the whole .menu-section if all its cards are
  hidden. ~5 min.

  Step 5 — Show a "no results" message
  If nothing matches, show a friendly message like "No dishes found — try a
  different search." Hide it when results exist. ~5 min.

  Step 6 — Add dietary filter buttons (optional)
  Add "Vegan" and "Dairy-Free" toggle buttons that work alongside the search,
  filtering by the existing .tag-vegan / .tag-dairy-free tags already on the
  cards. ~10 min.