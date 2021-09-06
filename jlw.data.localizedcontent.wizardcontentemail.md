[`< Back`](./)

---

# WizardContentEmail

Namespace: Jlw.Data.LocalizedContent



```csharp
public class WizardContentEmail : IWizardContentEmail
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WizardContentEmail](./jlw.data.localizedcontent.wizardcontentemail)<br>
Implements [IWizardContentEmail](./jlw.data.localizedcontent.iwizardcontentemail)

## Properties

### **GroupKey**



```csharp
public string GroupKey { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Subject**



```csharp
public string Subject { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **Body**



```csharp
public string Body { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **FormData**



```csharp
public object FormData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **WizardContentEmail(String, IEnumerable&lt;IWizardContentField&gt;, Object)**



```csharp
public WizardContentEmail(string parentKey, IEnumerable<IWizardContentField> fieldData, object formData)
```

#### Parameters

`parentKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fieldData` [IEnumerable&lt;IWizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

`formData` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./)
