[`< Back`](./)

---

# LocalizedGroupDataItemDataTablesInput

Namespace: Jlw.Data.LocalizedContent

Class LocalizedGroupDataItemDataTablesInput.
 Implements the Jlw.Utilities.Data.DataTables.DataTablesInput

```csharp
public class LocalizedGroupDataItemDataTablesInput : Jlw.Utilities.Data.DataTables.DataTablesInput, Jlw.Utilities.Data.DataTables.IDataTablesInput
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DataTablesInput → [LocalizedGroupDataItemDataTablesInput](./jlw.data.localizedcontent.localizedgroupdataitemdatatablesinput)<br>
Implements IDataTablesInput

## Properties

### **GroupKey**

Gets or sets the group key.

```csharp
public string GroupKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

### **FieldKey**

Gets or sets the field key.

```csharp
public string FieldKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field key.

### **Id**

Gets or sets the identifier.

```csharp
public long Id { get; set; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The identifier.

### **GroupFilter**



```csharp
public string GroupFilter { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **draw**



```csharp
public int draw { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **start**



```csharp
public int start { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **length**



```csharp
public int length { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **search**



```csharp
public DataTablesInputSearch search { get; set; }
```

#### Property Value

DataTablesInputSearch<br>

### **order**



```csharp
public IEnumerable<DataTablesInputOrder> order { get; set; }
```

#### Property Value

[IEnumerable&lt;DataTablesInputOrder&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **columns**



```csharp
public IEnumerable<DataTablesInputColumn> columns { get; set; }
```

#### Property Value

[IEnumerable&lt;DataTablesInputColumn&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

## Constructors

### **LocalizedGroupDataItemDataTablesInput()**



```csharp
public LocalizedGroupDataItemDataTablesInput()
```

---

[`< Back`](./)
