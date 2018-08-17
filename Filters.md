# General Filters
![Filter Pane](https://github.com/habjoc/logwizard/raw/master/src/images/general_1.png)

General filters are added, deleted or modified over the Filter Pane (`Alt-F`). On the lower half of the pane are Comboboxes and Textboxes to help you get started with your first filter.

## Anatomy of a Filter
A filter consists of **conditions, additions, comments** and a **title**. Each filter must have at least one condition, everything else is optional. Each conditions, addition, etc. has to be in a new line.

### Conditions
You can create your first condition quickly using the three boxes below the 'Filter' label/the Copy & Paste buttons.  
The first box contains the variable, which is one of the columns specified in the log syntax. If you just type `$` in the box you will get your first suggestion for an available variable. You can also click on the down arrow on the right side of the box to see all available variables.  

Possible variables/columns are:  
* `$level` - the category of the message (such as, INFO, DEBUG, ERROR, 
* `$msg` - the message
* `$class` - the class where the message was logged from
* `$date, $time` - the date or time of the message
* `$func, $ctx1...$ctx15` - extra context and columns (depending on your log syntax, you can decide to log extra information, such as - the module where the message is coming from)

The second box contains the operator connecting the first and the third box (the value box) you can click on the arrow on the right side of the second box to see all available operators.  

Operators with a `!` in front of them are negated.

Possible operators are:
* `=, !=` - matches if the variable is/isn't equal to the given value
* `startswith, !startswith` - matches if the variable starts/doesn't start with the given value
* `contains, !contains` - matches if the variable contains/doesn't contain the given value
* `any, none` - matches if the variable contains any/none of the subvalues in the given value. Each subvalue is separated by `|`. Example: `$msg any Kaspersky|Norton|Avg`
* `regex` - matches if the variables matches the value which has to be a regular expression.

As mentioned above, the third box is a textbox where the value belongs. You need to **press `Enter` or `Tab`** in order to add the condition to the filter. As soon as you do that the new condition will be added to the textbox below and you can press the `Apply` button to save and run the filter.  

If you have more than one condition in your filter, all conditions must yield true. The conditions within a filter are combined with the logic AND operator.

### Additions
To add additions like color to your filter click on the two color picker buttons below the filter list. The left button sets the match color which highlights the **part of the string** that matches the filter in the chosen color. The right color picker sets the color which highlights the **whole log line** that matches the filter.

You can also use the syntax `[color/match_color] [color_code]` i.e.: `color red` or `match_color #ffc16d`

The second addition is case sensitivity. Filters are **case sensitive** by default. You need to either add the `case-insensitive` addition line to your filter or uncheck the `Case-sensitive` checkbox.

### Comments and Titles
Each line beginning with a `#` is ignored (comment).

A filter may contain one line beginning with `##` which will be used as the title for this filter.

## The view, a collection of filters

* Filters in a view are evaluated top to bottom.
* A filter is existing only in its view - if you create a new view from scratch, you won't have any filters in that view.
* The first filter that matches will decide the color of the line (if the filter contains the `color` addition).
* All filters in a view are combined with the logic OR operator.

---

# Quick Filters/Snoops
![Quick Filters](https://github.com/habjoc/logwizard/raw/master/src/images/quick_filter.png)

To use quick filters select a line in the view. You will notice a little down arrow appearing on some columns (like Level). When you click on the arrow, the quick filter context opens and you can select common values to quickly filter those.