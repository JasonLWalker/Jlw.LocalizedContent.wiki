[`< Back`](./)

---

# WizardFormData

Namespace: Jlw.Data.LocalizedContent

Class WizardFormData.
 Implements the [WizardContentField](./jlw.data.localizedcontent.wizardcontentfield)

```csharp
public class WizardFormData : WizardContentField, ILocalizedContentField, IWizardContentField
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [LocalizedContentField](./jlw.data.localizedcontent.localizedcontentfield) → [WizardContentField](./jlw.data.localizedcontent.wizardcontentfield) → [WizardFormData](./jlw.data.localizedcontent.wizardformdata)<br>
Implements [ILocalizedContentField](./jlw.data.localizedcontent.ilocalizedcontentfield), [IWizardContentField](./jlw.data.localizedcontent.iwizardcontentfield)

## Properties

### **UseCardLayout**

Gets or sets a value indicating whether [use card layout].

```csharp
public bool UseCardLayout { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
true if [use card layout]; otherwise, false.

### **EditButton**

Gets or sets the edit button.

```csharp
public WizardButtonData EditButton { get; set; }
```

#### Property Value

[WizardButtonData](./jlw.data.localizedcontent.wizardbuttondata)<br>
The edit button.

### **Fields**

Gets or sets the fields.

```csharp
public IEnumerable<JToken> Fields { get; set; }
```

#### Property Value

[IEnumerable&lt;JToken&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The fields.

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

### **WizardFormData(String, IEnumerable&lt;WizardContentField&gt;, WizardButtonData)**

Initializes a new instance of the [WizardFormData](./jlw.data.localizedcontent.wizardformdata) class.

```csharp
public WizardFormData(string formKey, IEnumerable<WizardContentField> fieldData, WizardButtonData editButton)
```

#### Parameters

`formKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The form key.

`fieldData` [IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The field data.

`editButton` [WizardButtonData](./jlw.data.localizedcontent.wizardbuttondata)<br>
The edit button.

---

[`< Back`](./)
