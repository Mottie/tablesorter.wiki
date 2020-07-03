**Wiki**: Home | [[FAQ]] | [[Customize]] | [[Snippets]] | [[Search]] | [[Language]] | [[Changes]] | [[Older-changes-2.25.0]] | [[Older-changes-2.13.0]] | [Change summary](https://github.com/Mottie/tablesorter/wiki/Summary)

## Tablesorter Playgrounds
Use these demos to try out the available options.
*NOTE* some of these demos will not work over an **HTTPS** protocol!

### Basic demos
* [tablesorter basic](https://jsfiddle.net/Mottie/bbxxomhx/) - test all options & widgets (except the uitheme widget).
* [tablesorter UI theme](https://jsfiddle.net/Mottie/dn1r0cy7/) - test out the jQuery UI theme widget; separate because of the different stylesheets.
* [tablesorter Bootstrap with pager](https://jsfiddle.net/Mottie/z8Lacguz/) - test out Bootstrap with the pager plugin.
* tablesorter + pager ([addon](https://jsfiddle.net/Mottie/wty134u7/)/[widget](https://jsfiddle.net/Mottie/Lr6p93xu/)) - test tablesorter with the pager addon or widget.
* tablesorter + pager ajax ([addon](http://jsfiddle.net/Mottie/9nfu2ja5/)/[widget](http://jsfiddle.net/Mottie/ns6xhf5m/)) - this demo uses filltext.com, so there is no sorting or filtering.
* [tablesorter with child rows](http://jsfiddle.net/Mottie/sdsobvp9/)

### Basic Widget Demos
* [alignChar](https://jsfiddle.net/Mottie/1243bLxd/) (vertically align text by a specified character).
* [build-table](https://jsfiddle.net/Mottie/gzysy10p/) (build table from csv, json, etc).
* chart data with [Google](https://jsfiddle.net/Mottie/bfwyhr98/), [Highcharts](https://jsfiddle.net/Mottie/rc9b4pkm/), or FusionCharts.
* [columns](https://jsfiddle.net/Mottie/a4e0jnu8/) (highlight sorted columns).
* [columnSelector](https://jsfiddle.net/Mottie/mcn8o3yu/) (toggle viewed columns).
* [dragtable](https://jsfiddle.net/Mottie/xq3b6zcr/).
* [editable](https://jsfiddle.net/Mottie/s6nj8pcu/) (make columns contenteditable).
* [formatter](https://jsfiddle.net/Mottie/svfry8vh/).
* [grouping](https://jsfiddle.net/Mottie/4ac5kr3o/).
* [lazyload](https://jsfiddle.net/Mottie/m7vozo1x/).
* [math](https://jsfiddle.net/Mottie/uke86wLw/).
* [output](https://jsfiddle.net/Mottie/yL1qon7e/).
* [pager](https://jsfiddle.net/Mottie/Lr6p93xu/).
* [print](https://jsfiddle.net/Mottie/bdddtbts/).
* [reflow](https://jsfiddle.net/Mottie/h60apuz5/) ([reflow + columnSelector](https://jsfiddle.net/k8qjkL9p/)).
* [resizable](https://jsfiddle.net/Mottie/3yuz57w6/).
* [scroller](https://jsfiddle.net/Mottie/ft3qyjns/).
* [sortTbodies](https://jsfiddle.net/Mottie/254udgka/).
* [staticRow](https://jsfiddle.net/Mottie/3s60epzt/).
* [stickyHeaders](https://jsfiddle.net/Mottie/f36416oy/).
* [stickyHeaders (css3)](https://jsfiddle.net/Mottie/ask5oudx/).

### Themes (LESS &amp; others)
* tablesorter [LESS theme](http://codepen.io/Mottie/pen/eqBbn) -  modify the colors dynamically in this LESS theme demo!
* tablesorter [Bootstrap LESS theme](http://codepen.io/Mottie/pen/Ltzpi/) - modify the colors dynamically.
* tablesorter [Metro LESS theme](http://codepen.io/Mottie/details/gCslk/) - inspired by the [jTable.org](http://www.jtable.org/) metro styles.
* Materialize theme - using header [background images](http://jsfiddle.net/Mottie/7m44r1bv/) or [material icons widget](http://jsfiddle.net/Mottie/emuu5nkm/); also include the [Materialize](http://materializecss.com) overall theme; see issues [#1242](https://github.com/Mottie/tablesorter/issues/1242) &amp; [#1352](https://github.com/Mottie/tablesorter/pull/1352).
* High specificity [blue theme](https://jsfiddle.net/Mottie/k9uasLc7/) - applied to an outer table containing a nested table with a different theme; see [Stack Overflow](http://stackoverflow.com/q/41472634/145346).

## More demos

### Parsers
* Forms
  * [Dynamic checkbox sorting w/pager plugin & filter](http://jsfiddle.net/Mottie/y5dmhybr/) (11/14/2015; all necessary code included in `parser-input-select.js` file).
  * Older versions of parsers (do not use; kept here for reference)
    * [Dynamic checkbox sorting w/scroller widget](http://jsfiddle.net/h3z153hw/2/) (7/26/2015); see [issue #977](https://github.com/Mottie/tablesorter/issues/977).
    * [Dynamic checkbox sorting](http://jsfiddle.net/Mottie/abkNM/2889/) (12/25/2012); [updated for jQuery 1.7+](http://jsfiddle.net/Mottie/abkNM/4226/) (10/2/2014).
    * [Dynamic input value sorting](http://jsfiddle.net/Mottie/abkNM/4/).

* Dates
  * [Parse two digit years](http://jsfiddle.net/Mottie/abkNM/25/) (using "ddmmyy" format).
  * [Parse Dates with Sugar](http://jsfiddle.net/Mottie/abkNM/1446/); see [issue #247](https://github.com/Mottie/tablesorter/issues/247).
  * [Parse Month &amp; Weekday](http://jsfiddle.net/Mottie/abkNM/1541/).
  * [Parse counter times](http://jsfiddle.net/abkNM/4630/) (e.g. `10:30:40` 10 hours 30 minutes & 40 seconds); see this [Stackoverflow question](http://stackoverflow.com/questions/27021789/sorting-time-hhmmss-with-tablesorter-plugin).

* Other
  * [Currency Number (php) format](http://jsfiddle.net/Mottie/abkNM/8/) (updated 6/2/2012) - currency symbol follows the value (thanks to [locationRoura](http://wowmotty.blogspot.com/2011/06/jquery-tablesorter-missing-docs.html#bc_0_34B)).
  * Feet/inches &amp; fractions - [basic demo](http://jsfiddle.net/Mottie/abkNM/6/) &amp; [full demo](http://jsfiddle.net/Mottie/abkNM/154/) - these demos were made to answer this [Stackoverflow question](http://stackoverflow.com/questions/9451777/jquery-tablesorter-parser-for-height-and-fractions).
  * [File types](http://jsfiddle.net/Mottie/abkNM/1542/).
  * [Metric numbers](http://jsfiddle.net/Mottie/abkNM/382/) (including binary sizes, e.g. 1 Mb).
  * Title parser: ([basic](http://jsfiddle.net/Mottie/abkNM/5/) &amp; [extendable language support](http://mottie.github.io/tablesorter/docs/example-parsers-ignore-articles.html)) version - Ignore "The", "A" and "An" in book and movie titles.
  * [Generic version parser](http://jsfiddle.net/Mottie/abkNM/3156/) - see [Stackoverflow](http://stackoverflow.com/q/24329707/145346).
  * Sort [leading zeros](https://jsfiddle.net/Mottie/ewjg8mob/3/) - see [Stackoverflow](http://stackoverflow.com/q/42774883/145346).
  * [Sort grades](https://jsfiddle.net/w8qy26w0/) - see [issue #1407](https://github.com/Mottie/tablesorter/issues/1407).
  * [Remove Diacritics](https://jsfiddle.net/Mottie/9hetryfm/) - Similar to setting the `sortLocaleCompare` option, but uses browser built-in methods.

### Widgets

* ColumnSelector
  * [Multiple column selection in popup](http://jsfiddle.net/Mottie/9hLref4s/3/), using radio buttons.

* Dragtable
  * [Dragtable widget](http://akottr.github.io/dragtable/) (jQuery UI sortable widget required).
  * [Dragtable plugin](http://jsfiddle.net/Mottie/abkNM/4870/) (original demo before the widget was made).

* Editable
  * [Editable widget + jQuery UI Autocomplete](http://codepen.io/TheSin/pen/kFrBj) - thanks @[TheSin-](https://github.com/TheSin-)!
  * Using [jQuery Tabledit](https://github.com/markcell/jQuery-Tabledit) plugin - [demo](http://jsfiddle.net/Mottie/856bzzeL/851/); see [Stackoverflow](http://stackoverflow.com/q/34965057/145346).
  * [Use up and down arrows to navigate cells](https://jsfiddle.net/Mottie/eut2cxch/) - see [issue #1463](https://github.com/Mottie/tablesorter/issues/1463).

* Filter Widget
  * [External Control of filter widget select](http://jsfiddle.net/Mottie/abkNM/11/).
  * [External multi-select](http://jsfiddle.net/abkNM/9473/); see [issue #717](https://github.com/Mottie/tablesorter/issues/717).
  * [Save filters on reload](http://jsfiddle.net/Mottie/abkNM/898/); see [issue #146](https://github.com/Mottie/tablesorter/issues/146).
  * [Filter toggle buttons](http://jsfiddle.net/Mottie/abkNM/182/embedded/result/) - allows multiple filters; see [Stackoverflow](http://stackoverflow.com/questions/13440772/tablesorter-sort-multiple-checkboxes-multiple-columns/13514749).
  * [Modify the filters sent to server](http://jsfiddle.net/4mVfu/2063/) - this demo shows how you can modify the filters for MySQL to use `filter_startsWith` (or ends with) searchs; see [issue #526](https://github.com/Mottie/tablesorter/issues/526).
  * [No filter result message](http://jsfiddle.net/Mottie/4mVfu/2377/) (with pager) - see [Stackoverflow](http://stackoverflow.com/questions/23129215/tablefilter-plugin-with-null-data).
  * [No filter result message](http://jsfiddle.net/Mottie/4mVfu/5603/) (without pager) - see [Stackoverflow](http://stackoverflow.com/q/34505689/145346).
  * [Select option sorts using a custom parser](http://jsfiddle.net/Mottie/abkNM/6839/).
  * [Populate select from a LIST in the cell](http://jsfiddle.net/Mottie/abkNM/3080/) - see [Stackoverflow](http://stackoverflow.com/questions/24193481/tablesorter-select-box-with-a-custom-match-function).
  * [Populate select from a TABLE within the cell](http://jsfiddle.net/Mottie/abkNM/3081/).
  * [Show/hide rows from the filter](http://jsfiddle.net/Mottie/abkNM/3155/) - see [Stackoverflow](http://stackoverflow.com/q/24316468/145346).
  * [Add custom filters](http://jsfiddle.net/Mottie/43yh5kuf/) - add custom filter types to search from beginning or end of the content.
  * [Add jQuery selectmenu widget](http://jsfiddle.net/Mottie/abkNM/4406/) - apply a jQuery selectmenu widget to the filter row.
  * [Filter empty cells](http://jsfiddle.net/Mottie/856bzzeL/117/) - uses `filter_selectSource` along with `filter_functions`; see [Stackoverflow](http://stackoverflow.com/q/29482927/145346).
  * Always display a particular filter result; uses `filter_defaultFilter` and a `filter-match` header class:
    * [Example 1](http://jsfiddle.net/Mottie/856bzzeL/1085/) - see [Stackoverflow](http://stackoverflow.com/q/40899404/145346).
    * [Example 2](https://jsfiddle.net/Mottie/z3fh8woo/) - see [issue #1490](https://github.com/Mottie/tablesorter/issues/1490).
  * [Select2 v3.4.6](https://jsfiddle.net/Mottie/bbxxomhx/260/) - uses the `filter_formatter` option and the [`widget-filter-formatter-select2.js`](https://github.com/Mottie/tablesorter/blob/master/js/widgets/widget-filter-formatter-select2.js) file.
  * [Custom filter row](https://jsfiddle.net/Mottie/729pgngw/) - see [issue #1499](https://github.com/Mottie/tablesorter/issues/1499).
* Date Pickers
  * [Date range select](http://jsfiddle.net/Mottie/abkNM/12/) - using `filter_functions`.
  * [Bootstrap-daterangepicker](http://jsfiddle.net/abkNM/2188/) - uses [dangrossman/bootstrap-daterangepicker](https://github.com/dangrossman/bootstrap-daterangepicker) plugin.
  * [jQuery Date Range Picker](http://jsfiddle.net/Mottie/abkNM/8198/) - uses [longbill/jquery-date-range-picker](https://github.com/longbill/jquery-date-range-picker) plugin.
  * [jQuery Datepicker](http://jsfiddle.net/Mottie/abkNM/2914/) - uses [keith wood datepicker](http://keith-wood.name/datepick.html#range) plugin.
  * [jQuery Filament Group Datepicker](http://jsfiddle.net/Mottie/abkNM/2915/) - uses [Filament Group Date Range Picker](http://filamentgroup.com/lab/date-range-picker-using-jquery-ui-16-and-jquery-ui-css-framework.html) plugin.

* Grouping
  * Combine with math widget](https://jsfiddle.net/Mottie/st2p6uvs/) - this demo requires both the math & group widgets in the master branch (which will be released as v2.27.0).
  * Combine [Filter, Grouping & Ouput](https://jsfiddle.net/Mottie/4ac5kr3o/33/).

* Output
  * [Export selected option in column](https://jsfiddle.net/Mottie/4oyko0aw/) - By using the [`output_formatContent` callback](https://mottie.github.io/tablesorter/docs/example-widget-output.html#output_formatcontent), user selected options will be output instead of all options.
  * [Export parsed checkbox values](https://jsfiddle.net/Mottie/hsyw01m4/) in the `tbody` and include the column header text - see [issue #1565](https://github.com/Mottie/tablesorter/issues/1565).

* Pager
  * Custom pager controls: [beta-testing](http://jsfiddle.net/Mottie/pj1bb2ao/) &amp; [original](http://jsfiddle.net/Mottie/4mVfu/411/) from [Stackoverflow](http://stackoverflow.com/q/16841861/145346).
  * [Custom Pager with Progress bar](http://codepen.io/TheSin/pen/vGnAa) by [TheSin-](https://github.com/TheSin-).
  * Pager widget + [simplePagination.js](https://github.com/flaviusmatis/simplePagination.js); see [demo](http://jsfiddle.net/Mottie/yfwwzvL8/1/) & [Stackoverflow](http://stackoverflow.com/q/28950624/145346).

* Scroller
  * scroller with dynamic height: [version 1](http://jsfiddle.net/Mottie/txLp4xuk/2/), [version 2](http://jsfiddle.net/Mottie/abkNM/8037/) (see [issue #1212](https://github.com/Mottie/tablesorter/issues/1212).
  * [scroller to set row](http://jsfiddle.net/Mottie/mqv16pd4/43/); see [Stackoverflow](http://stackoverflow.com/q/34905537/145346).

* Sticky Headers
  * [CssStickyHeaders widget inside of a Magnific popup window](http://jsfiddle.net/abkNM/4615/); See [Stackoverflow](http://stackoverflow.com/q/26889280/145346).
  * [CssStickyHeaders with Bootstrap navbar](https://jsfiddle.net/Mottie/w8byx84o/); see [issue #1371](https://github.com/Mottie/tablesorter/issues/1371).

* Other
  * Automatic Row numbering ([with pager](http://jsfiddle.net/Mottie/4mVfu/1162/) &amp; [without pager](http://jsfiddle.net/Mottie/jgnw152m/)); see [Stackoverflow](http://stackoverflow.com/questions/18763027/jquery-tablesorter-index-column-insert).
  * Automatic Row numbering with [values instead of an index](http://jsfiddle.net/Mottie/abkNM/2829/). See [issue #616](https://github.com/Mottie/tablesorter/issues/616).
  * [Add a spacer after groups of same content](http://jsfiddle.net/Mottie/abkNM/10/) (updated 6/2/2012); see [Stackoverflow](http://stackoverflow.com/questions/9251256/jquery-tablesorter-possible-to-group-sorted-rows/9355781#9355781).

### Sorting
* Block sort (set sorter false) on a variable number of columns by [setting header class name](http://stackoverflow.com/a/9592289/145346) or [setting the `headers` option](http://jsfiddle.net/Mottie/abkNM/13/); see [issue #205](https://github.com/Mottie/tablesorter/issues/205).
* [External links that toggle sort direction](http://jsfiddle.net/Mottie/abkNM/109/)
* [Sort table using a dropdown list](http://jsfiddle.net/Mottie/abkNM/166/) - see [Stackoverflow](http://stackoverflow.com/a/9440400/145346); but updated to allow toggling of the sort.
* [Disable sorting when less than a minimum number of rows are present](http://jsfiddle.net/Mottie/abkNM/179/) and [remove ALL styling](http://jsfiddle.net/Mottie/abkNM/180/); see [issue #209](https://github.com/Mottie/tablesorter/issues/209).
* Change sorter to emulate [sugar.js' sort](http://sugarjs.com/sorting) ([demo](http://jsfiddle.net/Mottie/abkNM/189/); see [issue #212](https://github.com/Mottie/tablesorter/issues/212#issuecomment-12081478)).
* [Sort and filter multiple tables at once](http://jsfiddle.net/Mottie/abkNM/2485/).
* [Sort a column containing a range of numbers](http://jsfiddle.net/Mottie/abkNM/901/) -  see [Stackoverflow](http://stackoverflow.com/questions/16852837/range-of-numbers-in-a-column-with-tablesorter).
* [Move checked rows into a non-sortable tbody](http://jsbin.com/igijer/2/edit?js,output) - see [Stackoverflow](http://stackoverflow.com/q/16365368/145346).
* [Make sort arrows separate](http://jsfiddle.net/abkNM/2658/) - See [issue #601](https://github.com/Mottie/tablesorter/issues/601).
* [Dynamic `sortAppend`](http://jsfiddle.net/Mottie/abkNM/3267/) - see [issue #3](https://github.com/Mottie/tablesorter/issues/3).
* Sort column content:
  * Two different ways (by name or percentage); two methods: [method 1](http://jsfiddle.net/Mottie/abkNM/3393/) and [method 2](http://jsfiddle.net/Mottie/abkNM/3394/) (by [Banana](http://stackoverflow.com/users/2801037/banana)) - see [Stackoverflow](http://stackoverflow.com/q/24636761/145346).
  * [3+ data sets](http://jsfiddle.net/Mottie/s72h56wn/) with a link to sort (text separator required) - See this [Stackoverflow](http://stackoverflow.com/q/36060289/145346) question.
  * [3+ data sets](http://jsfiddle.net/Mottie/vk6frcyn/) with a select, then click header to sort - see [issue #1263](https://github.com/Mottie/tablesorter/issues/1263).
  * Using one set of data for ascending sort &amp; a different data for descending sort ([demo](http://jsfiddle.net/Mottie/abkNM/4971/)) - see [Stackoverflow](http://stackoverflow.com/q/27850608/145346).
* [Sort column on Double click](http://jsfiddle.net/Mottie/856bzzeL/903/) (dblclick).
* Set a [custom `textSorter` by header class name](http://jsfiddle.net/Mottie/v3e771cc/) - see [Stackoverflow](http://stackoverflow.com/q/39259954/145346).

### Misc
* [A basic demo](http://jsfiddle.net/Mottie/vCTHw/729/) that totals up columns and rows - it utilizes multiple tbodies in the table
* [Handling rowspans](http://jsfiddle.net/Mottie/abkNM/14/) in the data area of the table by replacing them with single cells
* Dealing with [anchors inside of a table with stickyHeaders](http://jsfiddle.net/Mottie/abkNM/896/) (Updated for version 2.4).
* Initializing & applying zebra widget [within jQuery UI tabs](http://jsfiddle.net/Mottie/abkNM/794/).
* [Tablesorter in jQuery UI tabs](http://jsfiddle.net/Mottie/abkNM/786/) - see [Stackoverflow](http://stackoverflow.com/q/16677472/145346).
* [Scroll to id with sticky headers](http://jsfiddle.net/abkNM/2178/)
* [Save child row state on page refresh](http://jsfiddle.net/Mottie/abkNM/2624/) - see [issue #595](https://github.com/Mottie/tablesorter/issues/595).
* [Make child rows manually sortable within a parent](http://jsfiddle.net/Mottie/abkNM/2987/) - see [issue #636](https://github.com/Mottie/tablesorter/issues/636#issuecomment-45022019) for limitations.
* [Dialog with ajax loaded table](http://jsfiddle.net/Mottie/fg85fzqj/) - see [Stackoverflow](http://stackoverflow.com/q/30320216/145346).
* Use with [Mark.js](https://github.com/julmot/mark.js/) - [basic](http://jsfiddle.net/Mottie/bbxxomhx/72/) & [per column](http://jsfiddle.net/Mottie/bbxxomhx/74/) - see [issue #1243](https://github.com/Mottie/tablesorter/issues/1243).
* [Hide wide content; click cell to show](http://jsfiddle.net/Mottie/mstoa6cm/).
* [Rotate Header Text](https://jsfiddle.net/Mottie/1xwa7oud/).
* [Handling parent &amp; child row checkboxes](https://jsfiddle.net/Mottie/tfhnh5d4/) where the parent row checkbox updates based on the child row checkbox state - see [Stackoverflow](http://stackoverflow.com/q/42842217/145346).
* [Heat map demo](https://jsfiddle.net/Mottie/wqs8u9bu/) modified from [this tutorial](http://www.designchemical.com/blog/index.php/jquery/jquery-tutorial-create-a-flexible-data-heat-map/).

### Plugins (3rd party)
* No longer supported: <del>[quicksearch](https://github.com/riklomas/quicksearch) plugin - [with pager](http://jsfiddle.net/Mottie/ZFZNF/16/) &amp; [without pager](http://jsfiddle.net/Mottie/ZFZNF/15/)</del>.
