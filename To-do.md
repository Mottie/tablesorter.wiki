# Priorities
\* Note: Priorities listed as A-D (A is highest), issue number and description.

## Core
* [ ] C [746](https://github.com/Mottie/tablesorter/issues/746) Core: rowspan/colspan
* [ ] C [485](https://github.com/Mottie/tablesorter/issues/485) Core: colspan for entire column not working.
* [ ] C [110](https://github.com/Mottie/tablesorter/issues/110) Core: rowspan/colspan
* [ ] B ... Core: update core to allow loading an array of rows & not build them into DOM
* [ ] C [658](https://github.com/Mottie/tablesorter/issues/658) Core: disable natural sort chunking.
* [ ] C [618](https://github.com/Mottie/tablesorter/issues/618) Core: addSorter
* [ ] B ... Core: fix getData, pass it a value (e.g. "filter", "parsed") and it returns true. needed when <th class="filter-false filter-parsed">
* [ ] C ... Core: debug/ debug.pager or debug.filter - show only debug info for specific widget or overall
* [ ] B ... Core: remove inner wrapper & inner; move position relative to header cell
* [ ] C ... Core: multiple character equivalents? http://stackoverflow.com/questions/29063847/tablesorter-sorting-the-czech-alphabet
* [ ] C ... build table from array (paged) - http://stackoverflow.com/q/22942176/145346; see [458](https://github.com/Mottie/tablesorter/issues/458)
* [ ] D ... Add removeRows method (needed for pager with removeRows true).

## New/considering
* [ ] C [410](https://github.com/Mottie/tablesorter/issues/410) Hierarchical sorting
* [ ] B [464](https://github.com/Mottie/tablesorter/issues/464) tablesorter toolbar
* [ ] C [413](https://github.com/Mottie/tablesorter/issues/413) Responsive theme/menu
* [ ] C [195](https://github.com/Mottie/tablesorter/issues/195) Widget - sort tbodies
* [ ] C ... Scroller2: New scroller widget to allow scrolling through an array of rows; building them into DOM as necessary (using [this code](http://jlongster.com/Removing-User-Interface-Complexity,-or-Why-React-is-Awesome) - scroll 1/2 way down until "Foo Bar ###" is seen)

## Widgets
* [ ] C ... Build: update docs - include <head> files - http://stackoverflow.com/questions/22274379/table-not-building

* [ ] B [501](https://github.com/Mottie/tablesorter/issues/501) ColumnSelector with multiple headers

* [ ] A ... Filter: customVal option (replaces `filter_formatter`) - related to [311](https://github.com/Mottie/tablesorter/issues/311)
* [ ] B ... Filter: allow pre-building filter row
* [ ] C ... Filter: jQuery UI selectmenu filterFormatter
* [x] C [596](https://github.com/Mottie/tablesorter/issues/596) Filter: ignore column option
* [ ] C [535](https://github.com/Mottie/tablesorter/issues/535) Filter: external search not updating
* [ ] C [311](https://github.com/Mottie/tablesorter/issues/311) Filter: completely custom row demo
* [ ] C ... Filter: setFilter should set last filter data if no filters are found?

* [ ] C [521](https://github.com/Mottie/tablesorter/issues/521) Group: set initial collapsed states
* [ ] C ... Group/Math: math widget work with group widget? http://stackoverflow.com/questions/28904067/is-it-possible-to-use-math-widget-on-group-widget

* [ ] B [883](https://github.com/Mottie/tablesorter/issues/883) Output download in Safari
* [ ] B ... Output widget callback on each cell - mind the colspan/rowspans
* [ ] B ... Output widget get parsed data
* [ ] B ... Output widget to get parsed data (inputs, select, checkboxes, etc)

* [ ] B [729](https://github.com/Mottie/tablesorter/issues/729) Pager child rows/ hide option
* [ ] B [458](https://github.com/Mottie/tablesorter/issues/458) Pager multiple tbody - actually build table from JSON object, see build table from array below

* [ ] B [874](https://github.com/Mottie/tablesorter/issues/874) Resizable not working after updateAll

* [ ] C [495](https://github.com/Mottie/tablesorter/issues/495) Scroller + reorder (this would also include the dragtable plugin)
* [ ] C [725](https://github.com/Mottie/tablesorter/issues/725) Scroller add something to ignore checkbox clicks?
* [ ] C [866](https://github.com/Mottie/tablesorter/issues/866) Scroller + resizable
* [ ] C [878](https://github.com/Mottie/tablesorter/issues/878) Scroller + contenteditable
* [x] C [884](https://github.com/Mottie/tablesorter/issues/884) Scroller + pager
* [ ] C [901](https://github.com/Mottie/tablesorter/issues/901) Scroller in a modal window (alignment issues)
* [ ] C [904](https://github.com/Mottie/tablesorter/issues/904) Scroller + filter (when using filter_formatter)
* [x] C [905](https://github.com/Mottie/tablesorter/issues/905) Scroller + columnSelector
* [ ] C [906](https://github.com/Mottie/tablesorter/issues/906) Scroller + 7 sub-issues from hell
* [ ] C [907](https://github.com/Mottie/tablesorter/issues/907) Scroller full height
* [ ] C [920](https://github.com/Mottie/tablesorter/issues/920) Scroller + stickyHeaders (no idea why this is needed)

## Abelt or next major update (v3)
* [ ] ... use MutationObserver instead of forcing dev to use "update" method.
* [ ] ... events return config (always)
* [ ] ... rename rows ( visible + hidden + filtered = total )
* [ ] ... $.tablesorter.addWidget( table, 'pager' ); // add widgets on the fly
* [ ] [393](https://github.com/Mottie/tablesorter/issues/393) Build table does all ajax processing (clean up pager)
* [ ] ... config.debug, config.pager.debug, config.core.debug, config.filter.debug, etc... reduce console spam (debug: true, false, all, "pager")
* [ ] ... integrate DISCUQ into docs
* [ ] ... filter_function( data )... combine (e, n, f, i, $r, c) into one parameter!

* [ ] [413](https://github.com/Mottie/tablesorter/issues/413) Bootstrap responsive theme
* [ ] [410](https://github.com/Mottie/tablesorter/issues/410) Hierarchical sorting
* [ ] [273](https://github.com/Mottie/tablesorter/issues/273) Tablesorter with large data sets
* [ ] [260](https://github.com/Mottie/tablesorter/issues/260) Keyboard accessibility
* [ ] [237](https://github.com/Mottie/tablesorter/issues/237) Reference column by id or class name
* [ ] [236](https://github.com/Mottie/tablesorter/issues/236) Mutli-column sorting
* [ ] [158](https://github.com/Mottie/tablesorter/issues/158) showProcessing gif animation - fix w/web workers?
* [ ] [141](https://github.com/Mottie/tablesorter/issues/141) Fix alphabetic equivalence operators
* [ ] [117](https://github.com/Mottie/tablesorter/issues/117) Enable/disable tablesorter
* [ ] [113](https://github.com/Mottie/tablesorter/issues/113) Filter child row specific column - https://github.com/christianbach/tablesorter/pull/49

* [ ] [463](https://github.com/Mottie/tablesorter/issues/463) Custom Formatter gists
* [ ] [105](https://github.com/Mottie/tablesorter/issues/105) Embedded images

* [ ] [152](https://github.com/Mottie/tablesorter/issues/152) Test suite
* [ ] [109](https://github.com/Mottie/tablesorter/issues/109) Docs + Jekyll pages
* [ ] [100](https://github.com/Mottie/tablesorter/issues/100) JSHint + build (build branch -> tablsorter WIP repo)

* [ ] [464](https://github.com/Mottie/tablesorter/issues/464) Widget - tablesorter toolbar
* [ ] [186](https://github.com/Mottie/tablesorter/issues/186) Widget - column reorder

* [ ] [398](https://github.com/Mottie/tablesorter/issues/398) Zepto? (development branch)
* [ ] [110](https://github.com/Mottie/tablesorter/issues/110) & [485](https://github.com/Mottie/tablesorter/issues/485) Rowspan functionality

## DONE
* [x] ... $.tablesorter.hasWidget('pager');
* [x] ... Filter data-column="0,1,2-4" (http://stackoverflow.com/q/26470602/145346)
* [x] ... add extraction methods for parsing, so an element can still use built-in parsers (input + date parser)
* [x] ... filter using ^ or $ alone
* [x] ... filter_defaultFilter option to set default filter type per column http://stackoverflow.com/questions/25275912/how-do-you-set-the-tablesorter-default-filter-type
* [x] ... make stickyHeaders attach to a div and make that sticky instead of the actual table
* [x] [135](https://github.com/Mottie/tablesorter/issues/135) Widget - Freeze left column(s)
* [x] [215](https://github.com/Mottie/tablesorter/issues/215) scroller + resizable
* [x] [335](https://github.com/Mottie/tablesorter/issues/335) Resize + stickyHeaders
* [x] [396](https://github.com/Mottie/tablesorter/issues/396) filter child row specific column
* [x] [564](https://github.com/Mottie/tablesorter/issues/564) Sticky separate scroll horiz & vert
* [x] [574](https://github.com/Mottie/tablesorter/issues/574) filter search through cell array (child rows, multiple values in cell) - http://stackoverflow.com/a/22916973/145346
* [x] [634](https://github.com/Mottie/tablesorter/issues/634) Scroller: clone colgroup & col into scroll widget headers
* [x] [641](https://github.com/Mottie/tablesorter/issues/641) Sticky: use onRenderHeader
* [x] [661](https://github.com/Mottie/tablesorter/issues/661) filter select issue?
* [x] [662](https://github.com/Mottie/tablesorter/issues/662) throttle resize mousemove
* [x] [724](https://github.com/Mottie/tablesorter/issues/724) Sticky: nested tables (cssSticky too?)
* [x] [727](https://github.com/Mottie/tablesorter/issues/727) Filter fix wildcard ("test|*")
* [x] [729](https://github.com/Mottie/tablesorter/issues/729) pager fixed height not set after filtering
* [x] [730](https://github.com/Mottie/tablesorter/issues/730) Pager, check ajaxURL before returning from pageMove
* [x] [731](https://github.com/Mottie/tablesorter/issues/731) Filter, option for filter cell class names
* [x] [732](https://github.com/Mottie/tablesorter/issues/732) Editable, update contenteditable on "update"/pager change
* [x] [733](https://github.com/Mottie/tablesorter/issues/733) Filter, do not update input on ajax complete
* [x] [742](https://github.com/Mottie/tablesorter/issues/742) Pager: fixedHeight on empty table
* [x] [743](https://github.com/Mottie/tablesorter/issues/743) Widgets: table class name/data attribute to apply widget instead of config option
* [x] [744](https://github.com/Mottie/tablesorter/issues/744) Grouping: add monthyear group
* [x] [904](https://github.com/Mottie/tablesorter/issues/904) Filter input clearing
