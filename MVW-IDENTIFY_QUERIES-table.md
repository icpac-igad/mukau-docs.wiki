## MVW IDENTIFY_QUERIES table

``IDENTIFY_QUERIES`` is a PostgreSQL table aimed to help composing selection queries (i.e. ``SELECT … FROM …``) necessary to provide the following kinds of functions:
* List geographical features (e.g. countries)
* Zoom To (e.g. Zoom to Country),
* Go To (e.g. Go to Town),
* Identify,
* generation of graphs, 
* search and display dates when an indicator is (or should be) available.

Such queries are composed using the values of the core columns of ``IDENTIFY_QUERIES``, that are ``ASELECT``, ``AFROM``, ``AWHERE``, ``AID``, ``ASPATIALCOLUMN``, ``AORDER_BY``, and ``AGROUP_BY``.

The three columns ``ID``, ``NAME`` and ``LAYER_NAME`` play as identifiers and links to the calling tool while other columns provide specific information for particular uses of the calling functions.

All the columns are described in detail in the next lines.


| Column             | Type                              | Description          |
|--------------------|-----------------------------------|----------------------|
| **ID**                 | NUMERIC(3,0) PRIMARY KEY          | Row identifier. Referenced in mapConfig.js by ``identifyQueriesId`` and in gisconfig.php by ``IDENTIFY_GRID_PROBING_GE``. _Possible values_: any integer (possibly set by a sequence if a “logic bunch of IDs” is not adopted). |
| **NAME**               | CHARACTER VARYING(55) NOT NULL    | Descriptive name of the record. _Possible values_: free text, usually composed by words stating the related function (e.g. “Identify” or “Zoom to”) and the targeted objects (e.g. ”Countries”, “Town”). |
| **LAYER_NAME**         | CHARACTER VARYING(75) NOT NULL    | Row identifier through a layer name. Referenced in mapConfig.js by ``queryableMultiple``, in zoomConfig.js by ``ztKey`` and ``ztAdtInfo``, in queryConfig.js by ``ln`` or ``tl``. _Possible values_: string corresponding to the name of a layer defined in any MapViewer’s configuration file. |
| **ASELECT**            | CHARACTER VARYING(1350) NOT NULL  | Contains the list of columns of the query this row is aimed to compose. _Possible values_: column name(s) as usually written between ``SELECT`` and ``FROM`` keywords. |
| **AFROM**              | CHARACTER VARYING(100) NOT NULL   | Contains the list of tables of the query this row is aimed to compose. _Possible values_: table name(s) as usually written after ``FROM`` keyword.|
| **AWHERE**             | CHARACTER VARYING(500)            | Contains the list of conditions of the query this row is aimed to compose. _Possible values_: condition(s) as usually written after ``WHERE`` keyword. |
| **AGROUP_BY**          | CHARACTER VARYING(20)             | _Group by_ condition(s) of the query this row is aimed to compose. _Possible values_: grouping clause as usually written after ``GROUP BY`` keyword. |
| **AORDER_BY**          | CHARACTER VARYING(50)             | _Order by_ condition(s) of the query this row is aimed to compose. _Possible values_: ordering clause as usually written after ``ORDER BY`` keyword. |
| **ASPATIALCOLUMN**     | CHARACTER VARYING(20) NOT NULL    | Name of the spatial column in the query composed by this row. _Possible values_: name of the spatial column; an alias can be necessary in queries with join(s). |
| **AID**                | CHARACTER VARYING(20) NOT NULL    | Name of the column that plays as identifier in the query composed by this row. _Possible values_: name of the identifier row; an alias can be necessary in queries with join(s). |
| **UPDATED_BY**         | CHARACTER VARYING(35)             | Person, function or procedure who did the last update of the row. _Possible values_: free text. |
| **UPDATED_WHEN**       | DATE                              | Date and time when the last update of the row was done. _Possible values_: any date, possibly set with ``now()`` function. |
| **IDENTIFY_TYPE**      | CHARACTER VARYING(25)             | Optionally used in queries composed for "Identify" function in order to specify which type of spatial query must be executed. _Possible values_: Two possible values available at the moment: 1) **``onlyoneclosest``** says to compose a spatial query in which only the object closest to the clicked point is returned. 2) **``withinkm[KK]_ scale[S]``** (e.g. ``withinkm25_scale350000``) says to compose a spatial query where all results falling in a buffer of [KK] kilometres (e.g. 25 km) from the clicked point at the scale 1:[S] (e.g. 1:350000) must be returned.|
| **NO_RESULTS_ALT_ID**  | NUMERIC(2,0)                      | Id of the spatial query to use if this query does not return any result. _Possible values_: an integer value; must be a value of ``IDENTIFY_QUERIES.ID``. |
| **ALT_QUERY**          | CHARACTER VARYING(20)             | Instruction to execute another query if a column has a given value. _Possible values_: mandatory syntax: ``[COLUMN];[VALUE];[ID]``. It means: "if ``COLUMN=VALUE``, then do the spatial query defined by the row with id=``ID``. |
| **CHECK_EXIST_COL**    | CHARACTER VARYING(75)             | Column whose existence must be checked before an operation of Identify or Zoom To. _Possible values_: any column name. |
| **TRIGGERED_QUERY**    | CHARACTER VARYING(100)            | List of definitions of queries to be triggered by the current query, defined by this row. Additional information can be specified. _Possible values_: definitions are separated by a semicolon ( `;` ). Each definition has syntax `T:I[,I,...]`, where `T`=table name, `I`=ID of the triggered query. More than one query can be set. It is also possible to specify additional information to be written in square brackets after each query id. _Additional information_ entries are separated by a pipe character; in each additional information the hash character ( `#` ) separates pieces of information, i.e.: 1) webpage ID, 2) time parameters, 3) buffer to be applied to the clicked point, 4) title.|

