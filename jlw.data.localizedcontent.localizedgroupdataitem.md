[`< Back`](./)

---

# LocalizedGroupDataItem

Namespace: Jlw.Data.LocalizedContent

Class to encapsulate a row from the [LocalizedGroupDataItems] database table

```csharp
public class LocalizedGroupDataItem : ILocalizedGroupDataItem
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [LocalizedGroupDataItem](./jlw.data.localizedcontent.localizedgroupdataitem)<br>
Implements [ILocalizedGroupDataItem](./jlw.data.localizedcontent.ilocalizedgroupdataitem)

## Properties

### **Id**



```csharp
public long Id { get; protected set; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **Language**

Gets or sets the language.

```csharp
public string Language { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The language.

### **GroupKey**

Gets or sets the group key.

```csharp
public string GroupKey { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

### **Key**

Gets or sets the key.

```csharp
public string Key { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The key.

### **Value**

Gets or sets the value.

```csharp
public string Value { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value.

### **Order**

Gets or sets the order.

```csharp
public int Order { get; protected set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The order.

### **Description**

Gets or sets the description.

```csharp
public string Description { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The description.

### **Data**

Gets or sets the data.

```csharp
public string Data { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The data.

### **AuditChangeType**



```csharp
public string AuditChangeType { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **AuditChangeBy**



```csharp
public string AuditChangeBy { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **AuditChangeDate**



```csharp
public DateTime AuditChangeDate { get; protected set; }
```

#### Property Value

[DateTime](https://docs.microsoft.com/en-us/dotnet/api/system.datetime)<br>

## Constructors

### **LocalizedGroupDataItem()**



```csharp
public LocalizedGroupDataItem()
```

### **LocalizedGroupDataItem(Object)**

Initializes a new instance of the [LocalizedGroupDataItem](./jlw.data.localizedcontent.localizedgroupdataitem) class.

```csharp
public LocalizedGroupDataItem(object o)
```

#### Parameters

`o` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The o.

## Methods

### **Initialize(Object)**

Initializes the specified o.

```csharp
public void Initialize(object o)
```

#### Parameters

`o` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The o.

---

[`< Back`](./)
