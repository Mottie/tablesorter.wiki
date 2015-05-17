\* Note: the three periods or digits preceding the text refers to the associated issue #.

## High Priority
* [ ] ... output widget to get parsed data (inputs, select, checkboxes, etc)
* [ ] [574](https://github.com/Mottie/tablesorter/issues/574) filter search through cell array (child rows, multiple values in cell) - http://stackoverflow.com/a/22916973/145346
* [ ] ... update core to allow loading an array of rows & not build them into DOM
* [ ] ... update scroller widget to allow scrolling through an array of rows; building them into DOM as necessary (using [this code](http://jlongster.com/Removing-User-Interface-Complexity,-or-Why-React-is-Awesome#p78) - scroll 1/2 way down until "Foo Bar ###" is seen)

## Med Priority
* [ ] [658](https://github.com/Mottie/tablesorter/issues/658) disable natural sort chunking.
* [ ] [618](https://github.com/Mottie/tablesorter/issues/618) addSorter
* [ ] ... fix getData, pass it a value (e.g. "filter", "parsed") and it returns true; needed when `<th class="filter-false filter-parsed">`
* [ ] [535](https://github.com/Mottie/tablesorter/issues/535) external search not updating
* [ ] [521](https://github.com/Mottie/tablesorter/issues/521) Group widget, set initial collapsed states
* [ ] [501](https://github.com/Mottie/tablesorter/issues/501) column selector with multiple headers
* [ ] [458](https://github.com/Mottie/tablesorter/issues/458) pager multiple tbody
* [ ] [463](https://github.com/Mottie/tablesorter/issues/463) tablesorter options
* [ ] [413](https://github.com/Mottie/tablesorter/issues/413) Responsive theme/menu
* [ ] [410](https://github.com/Mottie/tablesorter/issues/410) Hierarchical sorting
* [ ] [396](https://github.com/Mottie/tablesorter/issues/396) filter child row specific column
* [ ] [311](https://github.com/Mottie/tablesorter/issues/311) filter completely custom row demo
* [ ] [215](https://github.com/Mottie/tablesorter/issues/215) scroller + resizable
* [ ] [195](https://github.com/Mottie/tablesorter/issues/195) Widget - sort tbodies
* [ ] ... Add removeRows method (needed for pager with removeRows true)
* [ ] ... build table from array (paged) - http://stackoverflow.com/q/22942176/145346
* [ ] ... update build widget docs - include <head> files - http://stackoverflow.com/questions/22274379/table-not-building
* [ ] ... setFilter should set last filter data if no filters are found?
* [ ] ... Add options to sort child rows - see https://github.com/christianbach/tablesorter/pull/49

## Low Priority
* [ ] [495](https://github.com/Mottie/tablesorter/issues/495) Scroller widget + resizable/reorder

## Next Major Update (Version3)
* [ ] ... events return config (always)
* [ ] ... rename rows ( visible + hidden + filtered = total )
* [ ] ... $.tablesorter.addWidget( table, 'pager' ); // add widgets on the fly
* [ ] [335](https://github.com/Mottie/tablesorter/issues/335) Resize + sticky (v3)
* [ ] [393](https://github.com/Mottie/tablesorter/issues/393) Build table does all ajax processing (clean up pager)
* [ ] [335](https://github.com/Mottie/tablesorter/issues/335) Resize + stickyHeaders
* [ ] ... config.debug, config.pager.debug, config.core.debug, config.filter.debug, etc... reduce console spam (debug: true, false, all, "pager")
* [ ] ... integrate DISCUQ into docs

---
* [ ] [634](https://github.com/Mottie/tablesorter/issues/634) Make themes work with a fixed table layout
* [ ] [413](https://github.com/Mottie/tablesorter/issues/413) Bootstrap responsive theme
* [ ] [410](https://github.com/Mottie/tablesorter/issues/410) Hierarchical sorting
* [ ] [273](https://github.com/Mottie/tablesorter/issues/273) Tablesorter with large data sets
* [ ] [260](https://github.com/Mottie/tablesorter/issues/260) Keyboard accessibility
* [ ] [237](https://github.com/Mottie/tablesorter/issues/237) Reference column by id or class name
* [ ] [236](https://github.com/Mottie/tablesorter/issues/236) Mutli-column sorting
* [ ] [158](https://github.com/Mottie/tablesorter/issues/158) showProcessing gif animation - fix w/web workers?
* [ ] [141](https://github.com/Mottie/tablesorter/issues/141) Fix alphabetic equivalence operators
* [ ] [117](https://github.com/Mottie/tablesorter/issues/117) Enable/disable tablesorter
* [ ] [113](https://github.com/Mottie/tablesorter/issues/113) Filter row includes child rows

---
* [ ] [463](https://github.com/Mottie/tablesorter/issues/463) Custom Formatter gists
* [ ] [152](https://github.com/Mottie/tablesorter/issues/152) Test suite
* [ ] [109](https://github.com/Mottie/tablesorter/issues/109) Docs + Jekyll pages
* [ ] [105](https://github.com/Mottie/tablesorter/issues/105) Embedded images
* [ ] [100](https://github.com/Mottie/tablesorter/issues/100) JSHint + build

---
* [ ] [464](https://github.com/Mottie/tablesorter/issues/464) Widget - tablesorter toolbar
* [ ] [186](https://github.com/Mottie/tablesorter/issues/186) Widget - column reorder
* [ ] [135](https://github.com/Mottie/tablesorter/issues/135) Widget - Freeze left column(s)

---
* [ ] [398](https://github.com/Mottie/tablesorter/issues/398) Zepto?
* [ ] [110](https://github.com/Mottie/tablesorter/issues/110) & [485](https://github.com/Mottie/tablesorter/issues/485) Rowspan functionality

## Done
* [x] [724](https://github.com/Mottie/tablesorter/issues/724) make stickyHeaders attach to a div and make that sticky instead of the actual table.
* [x] [641](https://github.com/Mottie/tablesorter/issues/641) stickyHeaders use `onRenderHeader`
* [x] ... jQuery UI selectmenu <del>filterFormatter</del> (no `filterFormatter` function needed, see [this demo](http://jsfiddle.net/Mottie/abkNM/4406/))
* [x] ... filter using ^ or $ alone
* [x] ... $.tablesorter.hasWidget('pager');
* [x] [662](https://github.com/Mottie/tablesorter/issues/662) throttle resize mousemove
* [x] [661](https://github.com/Mottie/tablesorter/issues/661) filter select issue?
* [x] ... add extraction methods for parsing, so an element can still use built-in parsers (input + date parser)
* [x] ... add `filter_defaultFilter` option to set default filter type per column http://stackoverflow.com/q/25275912/145346
* [x] [596](https://github.com/Mottie/tablesorter/issues/596) Filter ignore column option
