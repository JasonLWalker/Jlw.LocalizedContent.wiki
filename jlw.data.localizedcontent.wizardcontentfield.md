[`< Back`](./)

---

# WizardContentField

Namespace: Jlw.Data.LocalizedContent

Class WizardContentField.
 Implements the [LocalizedContentField](./jlw.data.localizedcontent.localizedcontentfield)
 Implements the [IWizardContentField](./jlw.data.localizedcontent.iwizardcontentfield)

```csharp
public class WizardContentField : LocalizedContentField, ILocalizedContentField, IWizardContentField
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [LocalizedContentField](./jlw.data.localizedcontent.localizedcontentfield) → [WizardContentField](./jlw.data.localizedcontent.wizardcontentfield)<br>
Implements [ILocalizedContentField](./jlw.data.localizedcontent.ilocalizedcontentfield), [IWizardContentField](./jlw.data.localizedcontent.iwizardcontentfield)

## Properties

### **Label**



```csharp
public string Label { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Id**



```csharp
public long Id { get; protected set; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

### **GroupKey**



```csharp
public string GroupKey { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **FieldKey**



```csharp
public string FieldKey { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **FieldType**



```csharp
public string FieldType { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **FieldData**



```csharp
public string FieldData { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **FieldClass**



```csharp
public string FieldClass { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **ParentKey**



```csharp
public string ParentKey { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **DefaultLabel**



```csharp
public string DefaultLabel { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WrapperClass**



```csharp
public string WrapperClass { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WrapperHtmlStart**



```csharp
public string WrapperHtmlStart { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **WrapperHtmlEnd**



```csharp
public string WrapperHtmlEnd { get; protected set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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

### **GroupFilter**



```csharp
public string GroupFilter { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Order**



```csharp
public int Order { get; protected set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **WizardContentField()**



```csharp
public WizardContentField()
```

### **WizardContentField(Object)**



```csharp
public WizardContentField(object o)
```

#### Parameters

`o` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Methods

### **Initialize(Object)**



```csharp
public void Initialize(object o)
```

#### Parameters

`o` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **SetDisabledFlag(Boolean)**

Sets the disabled flag.

```csharp
public void SetDisabledFlag(bool isDisabled)
```

#### Parameters

`isDisabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if set to true [is disabled].

### **GetFieldData()**

Gets the field data.

```csharp
public JToken GetFieldData()
```

#### Returns

JToken<br>
JToken.

---

[`< Back`](./)
