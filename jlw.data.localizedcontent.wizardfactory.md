[`< Back`](./)

---

# WizardFactory

Namespace: Jlw.Data.LocalizedContent



```csharp
public class WizardFactory : IWizardFactory
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WizardFactory](./jlw.data.localizedcontent.wizardfactory)<br>
Implements [IWizardFactory](./jlw.data.localizedcontent.iwizardfactory)

## Properties

### **FormData**



```csharp
public object FormData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

## Constructors

### **WizardFactory(IWizardFactoryRepository)**



```csharp
public WizardFactory(IWizardFactoryRepository repository)
```

#### Parameters

`repository` [IWizardFactoryRepository](./jlw.data.localizedcontent.iwizardfactoryrepository)<br>

## Methods

### **CreateWizardContent(String, Object)**



```csharp
public IWizardContent CreateWizardContent(string groupKey, object formData)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`formData` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[IWizardContent](./jlw.data.localizedcontent.iwizardcontent)<br>

### **AddEmbeddedForm(String, IWizardContent, IEnumerable&lt;WizardContentField&gt;, Boolean, Boolean)**



```csharp
public void AddEmbeddedForm(string key, IWizardContent content, IEnumerable<WizardContentField> extraFields, bool isDisabled, bool hasEditButton)
```

#### Parameters

`key` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`content` [IWizardContent](./jlw.data.localizedcontent.iwizardcontent)<br>

`extraFields` [IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

`isDisabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

`hasEditButton` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **CreateWizardFormData(String, IEnumerable&lt;WizardContentField&gt;, WizardButtonData)**



```csharp
public WizardFormData CreateWizardFormData(string formKey, IEnumerable<WizardContentField> fieldData, WizardButtonData editButton)
```

#### Parameters

`formKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`fieldData` [IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

`editButton` [WizardButtonData](./jlw.data.localizedcontent.wizardbuttondata)<br>

#### Returns

[WizardFormData](./jlw.data.localizedcontent.wizardformdata)<br>

---

[`< Back`](./)
