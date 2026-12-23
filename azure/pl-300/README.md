[← Azure exams](../README.md) · [All exams](../../README.md)

# Azure PL-300: Power BI Data Analyst Associate — Free Practice Questions

10 sample questions from our full practice exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/azure/pl-300>)

## <a id="q-18225775"></a>Question 1

*Domain: Prepare the data*

You plan a report on a data source that you haven't used before. In Power BI Desktop, the connection dialog of this source offers no choice between Import and DirectQuery. Before you design the semantic model, you need to find out whether this source supports DirectQuery. What should you check?

- **A.** The workspace type of the target workspace
- **B.** The storage mode of the table after you load it
- **C.** The supported capabilities in the connector's article
- **D.** The DirectQuery options for the current file

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** DirectQuery is available with any Fabric or Power BI license, provided that the connector supports it. The type of the workspace therefore doesn't answer the question. Reference: <https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview>
- **B.** The property shows how the loaded table is currently configured. It may not show every mode that the connector supports, and you need the answer before you design the model. Reference: <https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode>
- **C.** Support depends on the connector. If DirectQuery isn't listed in the supported capabilities of the connector's article, that connector doesn't support it. Reference: <https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-use-directquery>
- **D.** These options hold the maximum number of connections per data source. They tune the queries to a source that is already used in DirectQuery mode and don't add DirectQuery support to a connector. Reference: <https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%2018225775%5D%20You%20plan%20a%20report%20on%20a%20data%20source%20that%20you%20haven't%20used%20bef&exam=PL-300&question=18225775>)

</details>

## <a id="q-819e1275"></a>Question 2

*Domain: Prepare the data*

The Source step of a query contains a Name column of the type Text. You add the following Power Query M step: = Table.SplitColumn(Source, "Name", Splitter.SplitTextByDelimiter(" "), {"First", "Last"}). In one row, Name contains only Paul. What does the Last column contain for this row?

- **A.** A conversion error
- **B.** An empty text value
- **C.** The value null
- **D.** The value Paul

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A missing part does not cause an error in Table.SplitColumn. The function fills the new column with the default value, which is null. Reference: <https://learn.microsoft.com/en-us/powerquery-m/table-splitcolumn>
- **B.** An empty text would have to be passed as the default argument. Without this argument, Table.SplitColumn uses null for missing parts. Reference: <https://learn.microsoft.com/en-us/powerquery-m/table-splitcolumn>
- **C.** The splitter returns only one part for this row. The default argument of Table.SplitColumn is not set, so the missing part is filled with null. Reference: <https://learn.microsoft.com/en-us/powerquery-m/table-splitcolumn>
- **D.** The only part goes into the first new column, so First contains Paul. Table.SplitColumn does not repeat it in the second column. Reference: <https://learn.microsoft.com/en-us/powerquery-m/table-splitcolumn>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%20819e1275%5D%20The%20Source%20step%20of%20a%20query%20contains%20a%20Name%20column%20of%20the%20typ&exam=PL-300&question=819e1275>)

</details>

## <a id="q-c4f0f73c"></a>Question 3

*Domain: Model the data*

A table visual lists the Amount of two products and a total. Both products have one row in the Sales table, and no filters are applied. Amount is a decimal number, uses the default summarization Sum, and has the format string \#,\#\#0. The visual shows 1 for each product and 3 as the total. A user reports the total as wrong. How should you explain the result?

- **A.** The format string rounds the stored values before they are summed.
- **B.** The format string converts the values to text, and the total counts them.
- **C.** The format string rounds the total, and the rows show the full values.
- **D.** The format string hides decimals, and the total sums the full values.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** If the stored values were rounded to 1 first, the total would be 2. The calculation uses the full values. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-format-strings-overview>
- **B.** A format string keeps the number type, so Amount is still summed. A count of the two rows would also return 2, not 3. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-format-strings-overview>
- **C.** The same format string applies to the rows and to the total. The rows show 1 because their decimals are hidden as well. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-format-strings-overview>
- **D.** A format string doesn't change the stored values. For example, 1.4 and 1.4 both appear as 1, but their sum is 2.8 and appears as 3. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-format-strings-overview>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%20c4f0f73c%5D%20A%20table%20visual%20lists%20the%20Amount%20of%20two%20products%20and%20a%20total.&exam=PL-300&question=c4f0f73c>)

</details>

## <a id="q-92de13d5"></a>Question 4

*Domain: Model the data*

You have the following measure: Blue Sales = VAR s = \[Total Sales\] RETURN CALCULATE(s, 'Product'\[Color\] = "Blue"). A table visual shows the measure by 'Product'\[Category\]. In the Bikes category, total sales are 500, of which 120 are for blue products. Across all categories, total sales are 2,000, of which 300 are for blue products. No other filters apply. A colleague expects the measure to return the sales of blue bikes. Which value does Blue Sales show in the Bikes row?

- **A.** 2,000
- **B.** 500
- **C.** 300
- **D.** 120

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** The variable is evaluated in the filter context of the row, which contains the Bikes category. Nothing in the measure removes this filter, so the total of all categories is not returned. Reference: <https://learn.microsoft.com/en-us/dax/var-dax>
- **B.** The variable is evaluated where it is defined, in the filter context of the Bikes row, and stores 500. The filter on Blue inside CALCULATE does not change a stored value. Reference: <https://learn.microsoft.com/en-us/dax/best-practices/dax-variables>
- **C.** This is the blue total of all categories. The row still filters by Bikes, and the filter on Blue has no effect on the stored value of the variable. Reference: <https://learn.microsoft.com/en-us/dax/best-practices/dax-variables>
- **D.** 120 would be the result of CALCULATE(\[Total Sales\], 'Product'\[Color\] = "Blue"). Here, CALCULATE receives a variable whose value was already calculated before the color filter applied. Reference: <https://learn.microsoft.com/en-us/dax/best-practices/dax-variables>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%2092de13d5%5D%20You%20have%20the%20following%20measure%3A%20Blue%20Sales%20%3D%20VAR%20s%20%3D%20%5BTotal%20&exam=PL-300&question=92de13d5>)

</details>

## <a id="q-7fce9c29"></a>Question 5

*Domain: Visualize and analyze the data*

Authors of your company's reports often format table columns with a color scale that has a middle color. When they select the Gradient style in the conditional formatting dialog, three company colors should already be proposed. You need to provide these colors in the JSON theme file. Which properties should you set?

- **A.** foreground, background and tableAccent
- **B.** minColor, midColor and maxColor
- **C.** minimum, center and maximum
- **D.** bad, neutral and good

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** foreground, background and tableAccent are structural colors for elements such as text, backgrounds and the outline of a table grid. They do not define the colors of a color scale. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/report-themes-create-custom>
- **B.** minColor, midColor and maxColor are the names by which a DAX measure refers to these theme colors. The theme file itself uses other property names for them, so these names do not meet the requirement for the JSON file. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/report-themes-create-custom>
- **C.** In the theme file, minimum, center and maximum set the gradient colors that the conditional formatting dialog uses, so authors start from the company colors for low, middle and high values. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/report-themes-create-custom>
- **D.** bad, neutral and good are the status colors of the KPI visual and the waterfall chart. They do not supply the gradient colors of the conditional formatting dialog. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/report-themes-create-custom>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%207fce9c29%5D%20Authors%20of%20your%20company's%20reports%20often%20format%20table%20columns&exam=PL-300&question=7fce9c29>)

</details>

## <a id="q-14842b8a"></a>Question 6

*Domain: Visualize and analyze the data*

You arranged five visuals by hand in the mobile layout of a report page. Later, you add a card to the page in the web layout. The card doesn't appear in the mobile layout. You need to show the card to phone users and keep your existing arrangement of the five visuals. What should you do in the mobile layout?

- **A.** Discard the mobile formatting changes of the five visuals.
- **B.** Drag the card from the Page visuals pane to the canvas.
- **C.** Use the auto-create option on the Page visuals pane.
- **D.** Show the card with the eye icon in the Selection pane.

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Discarding connects format settings to the desktop layout again. It doesn't add a visual to the canvas. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-create-mobile-optimized-report-format-visuals>
- **B.** The Page visuals pane lists the visuals of the report page. Dragging the card adds it to the existing mobile layout, and the five visuals stay where they are. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-create-mobile-optimized-report-initial-layout>
- **C.** Auto-create would place the card, but it first removes the layout on the canvas and then generates a new one. Your arrangement by hand would be replaced. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-create-mobile-optimized-report-mobile-layout-view>
- **D.** In the mobile layout, the Selection pane lists the visuals that are already on the canvas, and visibility can't be changed there. The card isn't on the canvas yet. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-create-mobile-optimized-report-order-layers>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%2014842b8a%5D%20You%20arranged%20five%20visuals%20by%20hand%20in%20the%20mobile%20layout%20of%20a%20&exam=PL-300&question=14842b8a>)

</details>

## <a id="q-ea63318f"></a>Question 7

*Domain: Visualize and analyze the data*

You have a chart that shows sales by quarter for six countries. The USA accounts for 98% of sales in quarter 1 and in quarter 2, and most of the growth between the quarters comes from the USA. You run Explain the increase on quarter 2. The result shows columns such as Category but doesn't highlight the USA. What is the most likely reason?

- **A.** The share of the USA in total sales hardly changed.
- **B.** The Country column has too many values to be included.
- **C.** Sales of the USA grew less than sales elsewhere.
- **D.** The analysis was run on the wrong quarter of the chart.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** The analysis looks for changes in the relative contribution to the total. The USA contributed 98% before and after, so it isn't considered interesting, although it accounts for most of the growth. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-insights>
- **B.** A column with a large number of values is considered less interesting. Here, the column has six countries, which is a small number. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-insights>
- **C.** The USA accounts for most of the growth. Its growth rate must also be close to the overall rate, because its share stayed at 98%. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-insights>
- **D.** The analysis compares the selected data point with the previous one. Selecting quarter 2 is right for the growth from quarter 1 to quarter 2. Reference: <https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-insights>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%20ea63318f%5D%20You%20have%20a%20chart%20that%20shows%20sales%20by%20quarter%20for%20six%20countri&exam=PL-300&question=ea63318f>)

</details>

## <a id="q-c2266984"></a>Question 8

*Domain: Manage and secure Power BI*

Guest1 is an external B2B guest user with a Pro license and the Contributor role in Workspace1. Workspace1 is on a paid Fabric capacity, and the tenant settings allow guests to create subscriptions. Guest1 is asked to subscribe three internal colleagues to a report but can't add them. User1, an internal employee with a Pro license, is also a Contributor in Workspace1. What should you do?

- **A.** Assign Guest1 the Admin role in Workspace1.
- **B.** Assign Guest1 a Pro license from your own organization.
- **C.** Allow Guest1 to send subscriptions to external users.
- **D.** Have User1 create the subscription for the colleagues.

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The restriction concerns guest users and not the level of the role. Guest1 could still subscribe only themselves. Reference: <https://learn.microsoft.com/en-us/power-bi/collaborate-share/end-user-subscribe>
- **B.** Guest1 already has a Pro license. Another license doesn't make a guest part of the organization, which is needed to subscribe others. Reference: <https://learn.microsoft.com/en-us/power-bi/collaborate-share/end-user-subscribe>
- **C.** The colleagues are internal, so a setting for external recipients doesn't apply. As a guest, Guest1 still can't subscribe others. Reference: <https://learn.microsoft.com/en-us/power-bi/collaborate-share/end-user-subscribe>
- **D.** B2B guest users can subscribe only themselves. User1 belongs to the organization and has the license and role that are needed to subscribe others. Reference: <https://learn.microsoft.com/en-us/power-bi/collaborate-share/end-user-subscribe>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%20c2266984%5D%20Guest1%20is%20an%20external%20B2B%20guest%20user%20with%20a%20Pro%20license%20and%20&exam=PL-300&question=c2266984>)

</details>

## <a id="q-15d83fd6"></a>Question 9

*Domain: Manage and secure Power BI*

A table named Account has two active relationships with the cross filter direction Both, one with AccountUser and one with AccountBranch. Row-level security rules exist on both of these tables. You plan to select Apply security filter in both directions for each relationship. What should you expect?

- **A.** You can select the option for both relationships, because both are active.
- **B.** You can select the option for neither of the two relationships.
- **C.** You can select the option for only one of the two relationships.
- **D.** You can select the option for both relationships if each rule has its own role.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Being active is necessary for the security filter to pass, but it does not lift the limit. The option is available for one of the bidirectional relationships of a table. Reference: <https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security>
- **B.** Several bidirectional relationships do not rule out the option. It can still be selected for one of them. Reference: <https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security>
- **C.** If a table takes part in several bidirectional relationships, the option can be selected for one of them only. The other rule needs a different design. Reference: <https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security>
- **D.** The limit applies to the relationships of the table and not to the roles. Splitting the rules over two roles does not allow a second selection. Reference: <https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%2015d83fd6%5D%20A%20table%20named%20Account%20has%20two%20active%20relationships%20with%20the%20&exam=PL-300&question=15d83fd6>)

</details>

## <a id="q-63b36fa1"></a>Question 10

*Domain: Model the data*

To reduce the size of an Import model, a company plans one semantic model for each of eight countries. Each model will load only the rows of its country from the same cloud database and will be shared only with the team there. All teams need the same report pages. Which additional work results from this design?

- **A.** Installing and maintaining a gateway for each country
- **B.** Creating and joining a fact table for each country
- **C.** Granting access and copying the report for each country
- **D.** Defining roles and testing row filters for each country

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** A gateway is used when the Power BI service can't access a source directly over the internet. All models read the same source, so the split by country doesn't create a need for one gateway per country. Reference: <https://learn.microsoft.com/en-us/power-bi/connect-data/service-gateway-onprem>
- **B.** Each model loads its rows into the same table structure. Nobody asked for a model that joins the countries again. Reference: <https://learn.microsoft.com/en-us/power-bi/guidance/import-modeling-data-reduction>
- **C.** Each semantic model needs its own permissions, and a duplicate report has to connect to each model. Parameters and template files can simplify this work. Reference: <https://learn.microsoft.com/en-us/power-bi/guidance/import-modeling-data-reduction>
- **D.** A model holds only the rows that its team may see. The split can therefore eliminate the need for row-level security. Reference: <https://learn.microsoft.com/en-us/power-bi/guidance/import-modeling-data-reduction>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BPL-300%2063b36fa1%5D%20To%20reduce%20the%20size%20of%20an%20Import%20model%2C%20a%20company%20plans%20one%20s&exam=PL-300&question=63b36fa1>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by Microsoft. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← Azure exams](../README.md) · [All exams](../../README.md)
