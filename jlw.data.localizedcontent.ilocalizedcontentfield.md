[`< Back`](./)

---

# ILocalizedContentField

Namespace: Jlw.Data.LocalizedContent

Class to encapsulate a row from the LocalizedContentFields database table

```csharp
public interface ILocalizedContentField
```

## Properties

### **Id**

Returns the unique Id of the record. Matches the [Id] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract long Id { get; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The identifier.

### **GroupKey**

Matches the [GroupKey] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string GroupKey { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

### **FieldKey**

Matches the [FieldKey] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string FieldKey { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field key.

### **FieldType**

Matches the [FieldType] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string FieldType { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The type of the field.

### **FieldData**

Matches the [FieldData] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string FieldData { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field data.

### **FieldClass**

Matches the [FieldClass] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string FieldClass { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The field class.

### **ParentKey**

Matches the [ParentKey] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string ParentKey { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The parent key.

### **DefaultLabel**

Matches the [DefaultLabel] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string DefaultLabel { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The default label.

### **WrapperClass**

Matches the [WrapperClass] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string WrapperClass { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The wrapper class.

### **WrapperHtmlStart**

Matches the [WrapperHtmlStart] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string WrapperHtmlStart { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The wrapper HTML start.

### **WrapperHtmlEnd**

Matches the [WrapperHtmlEnd] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string WrapperHtmlEnd { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The wrapper HTML end.

### **AuditChangeType**

Matches the [AuditChangeType] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string AuditChangeType { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The type of the audit change.

### **AuditChangeBy**

Matches the [AuditChangeBy] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract string AuditChangeBy { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The audit change by.

### **AuditChangeDate**

Matches the [AuditChangeDate] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract DateTime AuditChangeDate { get; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>
The audit change date.

### **GroupFilter**

The group filter that is used for the particular instance of the object

```csharp
public abstract string GroupFilter { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group filter.

### **Order**

Matches the [Order] column of the [LocalizedContentFields] table in the database.

```csharp
public abstract int Order { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The order.

---

[`< Back`](./)
