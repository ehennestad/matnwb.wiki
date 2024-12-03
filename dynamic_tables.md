
<a name="T_08D577BC"></a>
# <span style="color:rgb(213,80,0)">DynamicTables Tutorial</span>

This is a user guide to interacting with [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) objects in MatNWB.

<a name="beginToc"></a>
## Table of Contents
[Constructing a table with initialized columns](#H_2DB5BED9)
 
[Adding rows](#H_852A4629)
 
[Adding columns](#H_E4A8DA3A)
 
[Create MATLAB table and convert to dynamic table](#H_1EFACFF8)
 
&emsp;[Adding rows](#H_C41F4975)
 
&emsp;[Adding variables (columns)](#H_96389E9C)
 
&emsp;[Convert to dynamic table](#H_19F95E41)
 
[Enumerated (categorical) data](#H_0B1D20A6)
 
&emsp;[Warning Regarding EnumData](#H_6C316D0A)
 
[Ragged array columns](#H_427DEA7C)
 
&emsp;[Adding ragged array rows](#H_1FD4D1B4)
 
[Accessing row elements](#H_C769A818)
 
[Accessing column elements](#H_7B8701E7)
 
[Referencing rows of other tables](#H_235989C4)
 
[Creating an expandable table](#H_8F82154E)
 
[Multidimensional Columns](#H_5AC5C2AB)
 
&emsp;[Constructing multidimensional columns](#H_D5B16486)
 
&emsp;[Multidimensional ragged array columns](#H_C5AD0C8B)
 
&emsp;[Adding rows to multidimensional array columns](#H_C4208AC5)
 
[Learn More!](#H_986219A1)
 
&emsp;[Python Tutorial](#H_60B58573)
 
<a name="endToc"></a>
<a name="H_9689006E"></a>
# **MatNWB Setup**

Start by setting up your MATLAB workspace. The code below adds the directory containing the MatNWB package to the MATLAB search path. MatNWB works by automatically creating API classes based on a defined schema.

```matlab
%{
path_to_matnwb = '~/Repositories/matnwb'; % change to your own path location
addpath(genpath(pwd));
%}
```
<a name="H_2DB5BED9"></a>
# Constructing a table with initialized columns

The [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) class represents a column-based table to which you can add custom columns. It consists of a description, a list of columns , and a list of row IDs. You can create a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) by first defining the [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) objects that will make up the columns of the table. Each [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) object must contain the same number of rows. A list of rows IDs may be passed to the [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) using the id argument. Row IDs are a useful way to access row information independent of row location index. The list of row IDs must be cast as an [**ElementIdentifiers**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/ElementIdentifiers.html) object before being passed to the [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object. If no value is passed to id, an [**ElementIdentifiers**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/ElementIdentifiers.html) object with 0-indexed row IDs will be created for you automatically.


**MATLAB Syntax Note**:  Using column vectors is crucial to properly build vectors and tables. When defining individual values, make sure to use semi-colon (;) instead of instead of comma (,) when defining the data fields of these.

```matlab
col1 = types.hdmf_common.VectorData( ...
    'description', 'column #1', ...
    'data', [1;2] ...
);

col2 = types.hdmf_common.VectorData( ...
    'description', 'column #2', ...
    'data', {'a';'b'} ...
);

my_table = types.hdmf_common.DynamicTable( ...
    'description', 'an example table', ...
    'colnames', {'col1', 'col2'}, ...
    'col1', col1, ...
    'col2', col2, ...
    'id', types.hdmf_common.ElementIdentifiers('data', [0;1]) ...  % 0-indexed, for compatibility with Python
);
my_table
```

```TextOutput
my_table = 
  DynamicTable with properties:
             id: [1x1 types.hdmf_common.ElementIdentifiers]
       colnames: {'col1'  'col2'}
    description: 'an example table'
     vectordata: [2x1 types.untyped.Set]
```
<a name="H_852A4629"></a>
# Adding rows

You can add rows to an existing [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) using the object's <samp>addRow</samp> method. One way of using this method is to pass in the names of columns as parameter names followed by the elements to append. The class of the elements of the column must match the elements to append.

```matlab
my_table.addRow('col1', 3, 'col2', {'c'}, 'id', 2);
```
<a name="H_E4A8DA3A"></a>
# Adding columns

You can add new columns to an existing [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object using the <samp>addColumn</samp> method. One way of using this method is to pass in the names of each new column followed by the corresponding values for each new column. The height of the new columns must match the height of the table.

```matlab
col3 = types.hdmf_common.VectorData('description', 'column #3', ...
    'data', [100; 200; 300]);
col4 = types.hdmf_common.VectorData('description', 'column #4', ...
    'data', {'a1'; 'b2'; 'c3'});

my_table.addColumn('col3', col3,'col4', col4);
```
<a name="H_1EFACFF8"></a>
# Create MATLAB table and convert to dynamic table

As an alternative to building a dynamic table using the [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) and [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) data types, it is also possible to create a MATLAB table and convert it to a dynamic table. Lets create the same table as before, but using MATLAB's table class:

```matlab
% Create a table with two variables (columns):
T = table([1;2], {'a';'b'}, 'VariableNames', {'col1', 'col2'});
T.Properties.VariableDescriptions = {'column #1', 'column #2'};
```
<a name="H_C41F4975"></a>
## Adding rows
```matlab
T(end+1, :) = {3, 'c'};
```
<a name="H_96389E9C"></a>
## Adding variables (columns)
```matlab
T = addvars(T, [100;200;300], 'NewVariableNames',{'col3'});
T.Properties.VariableDescriptions{3} = 'column #3';

% Alternatively, a new variable can be added directly using dot syntax.
T.col4 = {'a1'; 'b2'; 'c3'};
T.Properties.VariableDescriptions{4} = 'column #4';
T
```
| |col1|col2|col3|col4|
|:--:|:--:|:--:|:--:|:--:|
|1|1|'a'|100|'a1'|
|2|2|'b'|200|'b2'|
|3|3|'c'|300|'c3'|

<a name="H_19F95E41"></a>
## Convert to dynamic table
```matlab
dynamic_table = util.table2nwb(T, 'A MATLAB table that was converted to a dynamic table')
```

```TextOutput
dynamic_table = 
  DynamicTable with properties:
             id: [1x1 types.hdmf_common.ElementIdentifiers]
       colnames: {'col1'  'col2'  'col3'  'col4'}
    description: 'A MATLAB table that was converted to a dynamic table'
     vectordata: [4x1 types.untyped.Set]
```
<a name="H_0B1D20A6"></a>
# Enumerated (categorical) data

[**<samp>EnumData</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_experimental/EnumData.html) is a special type of column for storing an enumerated data type. This way each unique value is stored once, and the data references those values by index. Using this method is more efficient than storing a single value many times, and has the advantage of communicating to downstream tools that the data is categorical in nature.

<a name="H_6C316D0A"></a>
## Warning Regarding EnumData

[**<samp>EnumData</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_experimental/EnumData.html) is currently an experimental feature and as such should not be used in a production environment.

```matlab
CellTypeElements = types.hdmf_common.VectorData(...
    'description', 'fixed set of elements referenced by cell_type' ...
    , 'data', {'aa', 'bb', 'cc'} ... % the enumerated elements
    );
CellType = types.hdmf_experimental.EnumData( ...
    'description', 'this column holds categorical variables' ... % properties derived from VectorData
    , 'data', [0, 1, 2, 1, 0] ... % zero-indexed offset to elements.
    , 'elements', types.untyped.ObjectView(CellTypeElements) ...
    );

MyTable = types.hdmf_common.DynamicTable('description', 'an example table');
MyTable.vectordata.set('cell_type_elements', CellTypeElements); % the *_elements format is required for compatibility with pynwb
MyTable.addColumn('cell_type', CellType);
```
<a name="H_427DEA7C"></a>
# Ragged array columns

A table column with a different number of elements for each row is called a "ragged array column." To define a table with a ragged array column, pass both the [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) and the corresponding [**VectorIndex**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorIndex.html) as columns of the [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object. The [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) columns will contain the data values. The [**VectorIndex**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorIndex.html) column serves to indicate how to arrange the data across rows. By convention the [**VectorIndex**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorIndex.html) object corresponding to a particular column must have have the same name with the addition of the '_index' suffix.


Below, the [**VectorIndex**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorIndex.html) values indicate to place the 1st to 3rd (inclusive) elements of the [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) into the first row and 4th element into the second row. The resulting table will have the cell {'1a'; '1b'; '1c'} in the first row and the cell {'2a'} in the second row.

```matlab

col1 = types.hdmf_common.VectorData( ...
    'description', 'column #1', ...
    'data', {'1a'; '1b'; '1c'; '2a'} ...
);

col1_index = types.hdmf_common.VectorIndex( ...
    'description', 'column #1 index', ...
    'target',types.untyped.ObjectView(col1), ...  % object view of target column
    'data', [3; 4] ...
);

table_ragged_col = types.hdmf_common.DynamicTable( ...
    'description', 'an example table', ...
    'colnames', {'col1'}, ...
    'col1', col1, ...
    'col1_index', col1_index, ...
    'id', types.hdmf_common.ElementIdentifiers('data', [0; 1]) ...  % 0-indexed, for compatibility with Python
);
```
<a name="H_1FD4D1B4"></a>
## Adding ragged array rows

You can add a new row to the ragged array column. Under the hood, the addRow method will add the appropriate value to the VectorIndex column to maintain proper formatting.

```matlab
table_ragged_col.addRow('col1', {'3a'; '3b'; '3c'}, 'id', 2);
```
<a name="H_C769A818"></a>
# Accessing row elements

You can access data from entire rows of a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object by calling the <samp>getRow</samp> method for the corresponding object. You can supply either an individual row number or a list of row numbers.

```matlab
my_table.getRow(1)
```
| |col1|col2|col3|col4|
|:--:|:--:|:--:|:--:|:--:|
|1|1|'a'|100|'a1'|


If you want to access values for just a subset of columns you can pass in the 'columns' argument along with a cell array with the desired column names

```matlab
my_table.getRow(1:3, 'columns', {'col1'})
```
| |col1|
|:--:|:--:|
|1|1|
|2|2|
|3|3|


You can also access specific rows by their corresponding row ID's, if they have been defined, by supplying a 'true' Boolean to the 'useId' parameter

```matlab
my_table.getRow(1, 'useId', true)
```
| |col1|col2|col3|col4|
|:--:|:--:|:--:|:--:|:--:|
|1|2|'b'|200|'b2'|


For a ragged array columns, the <samp>getRow</samp> method will return a cell with different number of elements for each row

```matlab
table_ragged_col.getRow(1:2)
```
| |col1|
|:--:|:--:|
|1|[{'1a'};{'1b'};{'1c'}]|
|2|1x1 cell|

<a name="H_7B8701E7"></a>
# Accessing column elements

To access all rows from a particular column use the .get method on the vectordata field of the [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object

```matlab

my_table.vectordata.get('col2').data
```

```TextOutput
ans = 3x1 cell    
'a'         
'b'         
'c'         
```
<a name="H_235989C4"></a>
# Referencing rows of other tables

You can create a column that references rows of other tables by adding a [**DynamicTableRegion**](file:///Users/cesar/Repositories/matnwb/doc/+types/+hdmf_common/DynamicTableRegion.html) object as a column of a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html). This is analogous to a foreign key in a relational database. The [**DynamicTableRegion**](file:///Users/cesar/Repositories/matnwb/doc/+types/+hdmf_common/DynamicTableRegion.html) class takes in an <samp>ObjectView</samp> object as argument. <samp>ObjectView</samp> objects create links from one object type referencing another.

```matlab
dtr_col = types.hdmf_common.DynamicTableRegion( ...
    'description', 'references multiple rows of earlier table', ...
    'data', [0; 1; 1; 0], ...  # 0-indexed
    'table',types.untyped.ObjectView(my_table) ...  % object view of target table
);

data_col = types.hdmf_common.VectorData( ...
    'description', 'data column', ...
    'data', {'a'; 'b'; 'c'; 'd'} ...
);

dtr_table = types.hdmf_common.DynamicTable( ...
    'description', 'test table with DynamicTableRegion', ...
    'colnames', {'data_col', 'dtr_col'}, ...
    'dtr_col', dtr_col, ...
    'data_col',data_col, ...
    'id',types.hdmf_common.ElementIdentifiers('data', [0; 1; 2; 3]) ...
);
```
<a name="H_08B16ECF"></a>
# Converting a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) **to a MATLAB table** 

You can convert a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object to a MATLAB table by making use of the object's  <samp>toTable</samp> method. This is a useful way to view the whole table in a human-readable format.

```matlab
my_table.toTable()
```
| |id|col1|col2|col3|col4|
|:--:|:--:|:--:|:--:|:--:|:--:|
|1|0|1|'a'|100|'a1'|
|2|1|2|'b'|200|'b2'|
|3|2|3|'c'|300|'c3'|


When the [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object contains a column that references other tables, you can pass in a Boolean to indicate whether to include just the row indices of the referenced table. Passing in <samp>false</samp> will result in inclusion of the referenced rows as nested tables.

```matlab
dtr_table.toTable(false)
```
| |id|data_col|dtr_col|
|:--:|:--:|:--:|:--:|
|1|0|'a'|1x4 table|
|2|1|'b'|1x4 table|
|3|2|'c'|1x4 table|
|4|3|'d'|1x4 table|

<a name="H_8F82154E"></a>
# Creating an expandable table

When using the default HDF5 backend, each column of these tables is an HDF5 Dataset, which by default are set to an unchangeable size. This means that once a file is written, it is not possible to add a new row. If you want to be able to save this file, load it, and add more rows to the table, you will need to set this up when you create the [**VectorData**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorData.html) and [**ElementIdentifiers**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/ElementIdentifiers.html) columns of a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) **.** Specifically, you must wrap the column data with a **DataPipe** object. The **DataPipe** class takes in maxSize and axis as arguments to indicate the maximum desired size for each axis and the axis to which to append to, respectively. For example, creating a **DataPipe** object with a *maxSize* value equal to <samp>[Inf, 1]</samp> indicates that the number of rows may increase indifinetely. In contrast, setting *maxSize*  equal to <samp>[8, 1]</samp> would allow the column to grow to a maximum height of 8.

```matlab
% create NwbFile object with required fields
file= NwbFile( ...
    'session_start_time', datetime('2021-01-01 00:00:00', 'TimeZone', 'local'), ...
    'identifier', 'ident1', ...
    'session_description', 'ExpandableTableTutorial' ...
    );

% create VectorData objects with DataPipe objects
start_time_exp = types.hdmf_common.VectorData( ...
    'description', 'start times column', ...
    'data', types.untyped.DataPipe( ...
        'data', [1, 2], ...  # data must be numerical
        'maxSize', Inf ...
    ) ...
);

stop_time_exp = types.hdmf_common.VectorData( ...
    'description', 'stop times column', ...
    'data', types.untyped.DataPipe( ...
        'data', [2, 3], ...  #data must be numerical
        'maxSize', Inf ...
    ) ...
);

random_exp = types.hdmf_common.VectorData( ...
    'description', 'random data column', ...
    'data', types.untyped.DataPipe( ...
        'data', rand(5, 2), ...  #data must be numerical
        'maxSize', [5, Inf], ...
        'axis', 2 ...
    ) ...
);

ids_exp = types.hdmf_common.ElementIdentifiers( ...
    'data', types.untyped.DataPipe( ...
        'data', int32([0; 1]), ...  # data must be numerical
        'maxSize', Inf ...
    ) ...
);
% create expandable table
colnames = {'start_time', 'stop_time', 'randomvalues'};
file.intervals_trials = types.core.TimeIntervals( ...
    'description', 'test expdandable dynamic table', ...
    'colnames', colnames, ...
    'start_time', start_time_exp, ...
    'stop_time', stop_time_exp, ...
    'randomvalues', random_exp, ...
    'id', ids_exp ...
);  
% export file
nwbExport(file, 'expandableTableTestFile.nwb');
```

Now, you can read in the file, add more rows, and save again to file

```matlab
readFile = nwbRead('expandableTableTestFile.nwb', 'ignorecache');
readFile.intervals_trials.addRow( ...
    'start_time', 3, ...
    'stop_time', 4, ...
    'randomvalues', rand(5,1), ...
    'id', 2 ...
    )
nwbExport(readFile, 'expandableTableTestFile.nwb');
```

 **Note: DataPipe** objects change how the dimension of the datasets for each column map onto the shape of HDF5 datasets. See [README](https://github.com/NeurodataWithoutBorders/matnwb#Data-Dimensions)  for more details.

<a name="H_5AC5C2AB"></a>
# Multidimensional Columns

The order of dimensions of multidimensional columns in MatNWB is reversed relative to the Python HDMF package (see [README](https://github.com/NeurodataWithoutBorders/matnwb#Data-Dimensions)  for detailed explanation). Therefore, the height of a multidimensional column belonging to a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object is defined by the shape of its last dimension. A valid [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) must have matched height across columns.

<a name="H_D5B16486"></a>
## Constructing multidimensional columns
```matlab
% Define 1D column
simple_col = types.hdmf_common.VectorData( ...
    'description', '1D column',...
    'data', rand(10,1) ...
);
% Define ND column
multi_col = types.hdmf_common.VectorData( ...
    'description', 'multidimensional column',...
    'data', rand(3,2,10) ...
);
% construct table
multi_dim_table = types.hdmf_common.DynamicTable( ...
    'description','test table', ...
    'colnames', {'simple','multi'}, ...
    'simple', simple_col, ...
    'multi', multi_col, ...
    'id', types.hdmf_common.ElementIdentifiers('data', (0:9)') ...  % 0-indexed, for compatibility with Python
);

```
<a name="H_C5AD0C8B"></a>
## Multidimensional ragged array columns

[**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) objects with multidimensional ragged array columns can be constructed by passing in the corresponding [**VectorIndex**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/VectorIndex.html) column

```matlab
% Define column with data
multi_ragged_col = types.hdmf_common.VectorData( ...
    'description', 'multidimensional ragged array column',...
    'data', rand(2,3,5) ...
);
% Define column with VectorIndex
multi_ragged_index = types.hdmf_common.VectorIndex( ...
    'description', 'index to multi_ragged_col', ...
    'target', types.untyped.ObjectView(multi_ragged_col),'data', [2; 3; 5] ...
);

multi_ragged_table = types.hdmf_common.DynamicTable( ...
    'description','test table', ...
    'colnames', {'multi_ragged'}, ...
    'multi_ragged', multi_ragged_col, ...
    'multi_ragged_index', multi_ragged_index, ...
    'id', types.hdmf_common.ElementIdentifiers('data', [0; 1; 2]) ...  % 0-indexed, for compatibility with Python
);
```
<a name="H_C4208AC5"></a>
## Adding rows to multidimensional array columns
<a name="H_14F20BE7"></a>

[**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) objects with multidimensional array columns can also be constructed by adding a single row at a time. This method makes use of **DataPipe** objects due to the fact that MATLAB doesn't support singleton dimensions for arrays with more than 2 dimensions. The code block below demonstrates how to build a [**DynamicTable**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+hdmf_common/DynamicTable.html) object with a mutidimensional raaged array column in this manner.

```matlab
% Create file
file = NwbFile( ...
    'session_start_time', datetime('2021-01-01 00:00:00', 'TimeZone', 'local'), ...
    'identifier', 'ident1', ...
    'session_description', 'test_file' ...
    );

% Define Vector Data Objects with first row of table
start_time_exp = types.hdmf_common.VectorData( ...
    'description', 'start times column', ...
    'data', types.untyped.DataPipe( ...
        'data', 1, ...  
        'maxSize', Inf ...
    ) ...
);
stop_time_exp = types.hdmf_common.VectorData( ...
    'description', 'stop times column', ...
    'data', types.untyped.DataPipe( ...
        'data', 10, ...  
        'maxSize', Inf ...
    ) ...
);
random_exp = types.hdmf_common.VectorData( ...
    'description', 'random data column', ...
    'data', types.untyped.DataPipe( ...
        'data', rand(3,2,5), ...  #random data
        'maxSize', [3, 2, Inf], ...
        'axis', 3 ...
    ) ...
);
random_exp_index = types.hdmf_common.VectorIndex( ...
    'description', 'index to random data column', ...
     'target',types.untyped.ObjectView(random_exp), ...
    'data', types.untyped.DataPipe( ...
        'data', uint64(5), ...  
        'maxSize', Inf ...
    ) ...
);
ids_exp = types.hdmf_common.ElementIdentifiers( ...
    'data', types.untyped.DataPipe( ...
        'data', int64(0), ...  # data must be numerical
        'maxSize', Inf ...
    ) ...
);
% Create expandable table
colnames = {'start_time', 'stop_time', 'randomvalues'};
file.intervals_trials = types.core.TimeIntervals( ...
    'description', 'test expdandable dynamic table', ...
    'colnames', colnames, ...
    'start_time', start_time_exp, ...
    'stop_time', stop_time_exp, ...
    'randomvalues', random_exp, ...
    'randomvalues_index', random_exp_index, ...
    'id', ids_exp ...
);  
% Export file
nwbExport(file, 'multiRaggedExpandableTableTest.nwb');
% Read in file
read_file = nwbRead('multiRaggedExpandableTableTest.nwb', 'ignorecache');
% add individual rows
read_file.intervals_trials.addRow( ...
    'start_time', 2, ...
    'stop_time', 20, ...
    'randomvalues', rand(3,2,6), ...
    'id', 1 ...
);
read_file.intervals_trials.addRow( ...
    'start_time', 3, ...
    'stop_time', 30, ...
    'randomvalues', rand(3,2,3), ...
    'id', 2 ...
);
read_file.intervals_trials.addRow( ...
    'start_time', 4, ...
    'stop_time', 40, ...
    'randomvalues', rand(3,2,8), ...
    'id', 3 ...
);

```
<a name="H_74365C7F"></a>
<a name="H_986219A1"></a>
# Learn More!
<a name="H_60B58573"></a>
## Python Tutorial

[DynamicTable Tutorial](https://hdmf.readthedocs.io/en/stable/tutorials/plot_dynamictable_tutorial.html#sphx-glr-tutorials-plot-dynamictable-tutorial-py)

