# Typeset — Tasks

## To Do (immediate)
- [ ] Documentation header link is a placeholder (`#`) — needs a real URL
- [ ] * We should be able to change the sample text. The Alice in Wonderland text will have text for all page types.
    * The user can create a new Sample Text and assign it a name.
    * All page types will be shown, the user should be able to “enable” a page, like Body Text and they should be able to paste whatever text they want.
    * If a page type is not defined, like the copyright one, it will be fetched at runtime from the Alice in wonderland one.
    * The user can add any number of Sample texts, and they’ll show up in a combo box on the status bar for the user to select one.
    * That Sample text object will have a Short Name (Alice), to display in the UI, and a Long Name (Alice In Wonderland), Author, Copyright Notice.
    * We should be able to add a new text sample or import it
  * As an option we can display the page type outside of the page in the bottom left corner.
  * The Body Text should support double page, in order to the able to show headers / footer. We will add a property to the page types to indicate if they support dual pages or not.
    * Visualization Types for Double Page:
      * One Page, display maybe a folded corner to indicate there is another page and switch from one to another. Maybe the old page could slide to the left and the new one enter from the right
      * Double Page
      * Two pages, one above the other
      * Display in the lower left corner, “[Page Type] Left” and “[Page Type] Right. Regardless if show page type is enabled or not.
  * On the page type selector, on the upper left corner we have the list of page types we have enabled. We can enable/disable show all sections to display grayed out the ones hidden. Add enable/disable minimap and, using the same technology you used for the presets thumbnail, create mini views of the pages and show them on the  session selector. The way to display that is up to you.
  * When showing the pages, if some text is clicked show in the status bar the Style Name and the font/size /etc. Clean that when nothing is selected and update as the cursor moves

## Backlog
- [ ] Remaining sections: Foreword, Epilogue, Endnotes, Acknowledgments, Glossary…
- [ ] Startup tutorial / first-run walkthrough
- [ ] Image flourishes for chapter openers (user-supplied ornament images)
- [ ] docx/dotx export, or Word / Google Docs extension

## Feedback
(User feedback lands here; move to To Do when actionable, check off when done.)

## Done
- [x] GitHub header link → https://github.com/pedronavf/typeset (2026-07-07)
- [x] Theme Light/Dark/Auto, project name field, History dialog, scroll spy, status bar keycaps, JSON load/validation (previous sessions)
