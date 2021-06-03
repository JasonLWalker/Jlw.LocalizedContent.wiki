[`< Back`](./)

---

# WizardContent

Namespace: Jlw.Data.LocalizedContent



```csharp
public class WizardContent : IWizardContent
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WizardContent](./jlw.data.localizedcontent.wizardcontent)<br>
Implements [IWizardContent](./jlw.data.localizedcontent.iwizardcontent)

## Properties

### **FormData**



```csharp
public object FormData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **GroupKey**



```csharp
public string GroupKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Heading**



```csharp
public string Heading { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Body**



```csharp
public string Body { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **FieldData**



```csharp
public object FieldData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

### **Buttons**



```csharp
public IEnumerable<WizardButtonData> Buttons { get; set; }
```

#### Property Value

[IEnumerable&lt;WizardButtonData&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

### **Forms**



```csharp
public IEnumerable<WizardFormData> Forms { get; set; }
```

#### Property Value

[IEnumerable&lt;WizardFormData&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

## Constructors

### **WizardContent(IEnumerable&lt;IWizardContentField&gt;, Object)**



```csharp
public WizardContent(IEnumerable<IWizardContentField> fieldData, object formData)
```

#### Parameters

`fieldData` [IEnumerable&lt;IWizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

`formData` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./)
