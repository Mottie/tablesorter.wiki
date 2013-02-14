Milestones: <a href="#m2.7">2.7</a> | <a href="#m2.6">2.6</a> | <a href="#m2.5">2.5</a> | <a href="#m2.4">2.4</a> | <a href="#m2.3">2.3</a> | <a href="#m2.2">2.2</a> | <a href="#m2.1">2.1</a> | <a href="#m2.0.6">2.0.6+ (fork created)</a>

# Filter Widget Change Log

## <a name="m2.7">Version 2.7</a>

<a name="v2.7.3"></a>
#### Version 2.7.3 (1/10/2013)

* Fixed a serious bug in the filter widget that was breaking the widget completely if `filter_functions` was not defined (introduced in v2.7.2). Fixes [issue #213](https://github.com/Mottie/tablesorter/issues/213).

<a name="v2.7.2"></a>
#### Version 2.7.2 (1/8/2013)

* Updated filter widget to update the filter-select when an update event is triggered. See [this StackOverflow question](http://stackoverflow.com/q/14223044/145346).

<a name="v2.7.1"></a>
#### Version 2.7.1 (1/4/2013)

* Fixed pager issues:
 * Pager status will now update properly while filtering rows.
 * Pager status will also update properly after sorting filtered rows.

## <a href="m2.6">Version 2.6</a>

<a name="v2.6"></a>
#### Version 2.6 (12/18/2012)

* Improved pager AJAX support:
  * Added `filter_serversideFiltering` filter widget option (default is `false`) which when `true` will disable client-side filter widget processing.
  * Added a `filterList` (`{filterList:fcol}`) ajax parameter to the pager's `ajaxUrl` option.

## <a href="m2.4">Version 2.4</a>

<a name="v2.4.6"></a>
#### Version 2.4.6 (10/25/2012)

* Filter widget select dropdowns will now trim extra spaces before adding them as an option. Fixes [issue #161](https://github.com/Mottie/tablesorter/issues/161).

<a name="v2.4.3"></a>
#### Verision 2.4.3(10/13/2012)

* Fixed an error with the filter widget using parsed data. Fixes [issue #149](https://github.com/Mottie/tablesorter/issues/149).

<a name="v2.4.2"></a>
#### Version 2.4.2 (10/13/2012)

* Updated LESS theme to include filter widget styling, column widget footer styling and themes.

<a name="v2.4"></a>
#### Version 2.4 (8/19/2012)

* Added the ability to enter operators into the filter. Added `< <= >= > ! =`
	* Click any of the following buttons to perform a search in the table below. Click and scroll down!
	* To find values greater than 10, enter `>10`.
	* To find letters less than M, enter `<button class="search" data-filter-column="1" data-filter-text="<m">&lt;m</button>`, but to find letters greater than M, enter `<button class="search" data-filter-column="1" data-filter-text=">=n">&gt;=n</button>`, because `<button class="search" data-filter-column="1" data-filter-text=">m">&gt;m</button>` will include `ma` because `ma > m`.
	* To find people that don't have "son" in their name, enter `<button class="search" data-filter-column="2" data-filter-text="!son">!son</button>` or to only look for males, enter `!female`.
	* Exact matches can be done using quotes, as before, or by using an equal sign `=`, e.g. find the exact number 10 by using `<button class="search" data-filter-column="0" data-filter-text="10=">10=</button>`.
	* <strong>Note #1</strong> In currency, percent or other numerical columns with numbers, the operators will ignore these extra symbols when parsing the value. So to find values greater than 30%, ignore the percent sign and use <button class="search" data-filter-column="5" data-filter-text=">30">&gt; 30</button>.
	* <strong>Note #2</strong> when using any of the above operators, the child row content is ignored even if `filter_childRows` is set to `true`.
* Added "filterStart" and "filterEnd" triggered events on the table. This is used by the updated pager plugin to allow it to work with the filter widget.
* Added `filter_columnFilters` option which when `true` will add a filter to each column. If `false`, no filter row is added.
* Added `filter_reset` option which will contain a jQuery selector pointing to a reset element (button or link).
* Added `filter_useParsedData` option
	* When `true`, ALL filter searches will only use parsed data.
	* To only use parsed data in specific columns, set this option to `false` and use any of the following (they all do the same thing), set in order of priority:
		* jQuery data `data-filter="parsed"`.
		* metadata `class="{ filter: 'parsed'}"`. This requires the metadata plugin.
		* headers option `headers : { 0 : { filter : 'parsed' } }`.
		* header class name `class="filter-parsed"`.
	* Remember that parsed data most likely doesn't match the actual table cell text, `20%` becomes `20` and `Jan 1, 2013 12:01 AM` becomes `1357020060000`.
* Added a method to apply a filter to the table when `filter_columnFilters` is `false` by triggering a search on the table. Search by columns:

        ```javascript
        // *** applies to both basic & advanced filter widgets ***
        // search using an array - the index of the array matches the column index
        // [ column0, column1, column2, ..., columnN ]
        var columns = []; // undefined array elements are treated as an empty search ''
        columns[4] = '2?%'; // is equivalent to defining the array this way [ '', '', '', '2?%' ]
        $('table').trigger('search', [columns]);
        ```

## <a href="m2.3">Version 2.3</a>

<a name="v2.3.6"></a>
#### Version 2.3.6 (6/1/2012)

* Include filter input boxes placeholder text by adding `data-placeholder` to the column header cell; e.g. `data-placeholder="First Name"`. See the examples in the HTML code block below.
* Exact match added. Add a quote (single or double) to the end of the string to find an exact match. In the first column enter `Clark"` to only find Clark and not Brandon Clark.
* Wild cards added:
  * `?` (question mark) finds any single non-space character.<br>In the discount column, adding `2?%` in the filter will find all percentages between "10%" and "19%". In the last column, `J?n` will find "Jun" and "Jan".
  * `*` (asterisk) finds multiple non-space characters.<br>In the first column below Enter `B*` will find multiple names starting with "B". Now add a space at the end, and "Bruce" will not be included in the results.
* Regex method added.
  * Use standard regex within the filter to filter the columns.
  * For example enter `/20[1-9]\d/` or `/20[^0]\d/` in the last column to find all dates greater than 2009.
  * Another example would be to switch the `filter_ignoreCase` value to `false` and then enter `/JAN/i` to find "Jan" with a case-insenstive regex flag.
* Added `filter_functions` option which allows you to add a custom filter function for a column or to a dropdown list. Please see the <a href="example-widget-filter-custom.html">jQuery filter widget, advanced</a> demo for more details.

<a name="v2.3.4"></a>
#### Version 2.3.4 (5/20/2012)

* Added `widgetOptions.filter_ignoreCase` option which makes the search case-insensitive, when `true`.
* Added `widgetOptions.filter_searchDelay` option which delays the search giving the user time to type in the search string.

<a name="v2.3"></a>
#### Version 2.3 (5/8/2012)

* The filter widget can be disabled using any of the following methods (they all do the same thing), in order of priority:
  * jQuery data `data-filter="false"`.
  * metadata `class="{ filter: false }"`. This requires the metadata plugin.
  * headers option `headers : { 0 : { filter: false } }`.
  * header class name `class="filter-false"`.
  * <strike>As of this version, this widget <strong>can no longer be applied to the original plugin</strong>.</strike>. Fixed in v2.3.3.

## <a href="m2.1">Version 2.1</a>

<a name="v2.1"></a>
#### Version 2.1 (3/7/2012)

* Replaced `widgetFilterChildRows` option with `widgetOptions.filter_childRows`.
* Added `widgetOptions.filter_startsWith` option which when `true`, allows you to search the table from the starting of the table cell text. Use the toggle button to see the difference, and that it can be dynamically changed!.
* Added `widgetOptions.filter_cssFilter` option which allows you to defined the css class applied to the filter row and each search input.

* Additional filter widget specific options are included in the javascript below, with explanations.
* Please note that using the pager plugin with this filter widget will have <em>unexpected results</em> - I haven't found a fix for this problem.

## <a href="m2.0.6">Version 2.0.6+ (fork)</a>

<a name="v2.0.20"></a>
#### Version 2.0.20 (2011-09-16)

* A filter header option and header class name check was added to allow disabling the filter in a specific column.
* Added "filter" to the "headers" option to allow disabling the filter option for a specific column - thanks jizo!
* Added "filter-false" class, that when applied will disable the filter widget for that column.
* Updated the headers docs and the filter widget demo.