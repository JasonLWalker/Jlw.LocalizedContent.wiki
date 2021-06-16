[`< Back`](./)

---

# LocalizedContentFieldDataTablesInput

Namespace: Jlw.Data.LocalizedContent

Class LocalizedContentFieldDataTablesInput.
 Implements the Jlw.Utilities.Data.DataTables.DataTablesInput

```csharp
public class LocalizedContentFieldDataTablesInput : Jlw.Utilities.Data.DataTables.DataTablesInput, Jlw.Utilities.Data.DataTables.IDataTablesInput
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → DataTablesInput → [LocalizedContentFieldDataTablesInput](./jlw.data.localizedcontent.localizedcontentfielddatatablesinput)<br>
Implements IDataTablesInput

## Properties

### **Id**

Gets or sets the identifier.

```csharp
public long Id { get; set; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The identifier.

### **FieldType**

Gets or sets the type of the field.

```csharp
public string FieldType { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The type of the field.

### **FieldKey**

Gets or sets the field key.

```csharp
public string FieldKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field key.

### **GroupKey**

Gets or sets the group key.

```csharp
public string GroupKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

### **ParentKey**

Gets or sets the parent key.

```csharp
public string ParentKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The parent key.

### **GroupFilter**

Gets or sets the group filter.

```csharp
public string GroupFilter { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group filter.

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

### **LocalizedContentFieldDataTablesInput()**



```csharp
public LocalizedContentFieldDataTablesInput()
```

---

[`< Back`](./)
