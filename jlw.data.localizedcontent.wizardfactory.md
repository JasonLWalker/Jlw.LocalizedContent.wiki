[`< Back`](./)

---

# WizardFactory

Namespace: Jlw.Data.LocalizedContent

Class WizardFactory.
 Implements the [IWizardFactory](./jlw.data.localizedcontent.iwizardfactory)

```csharp
public class WizardFactory : IWizardFactory
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [WizardFactory](./jlw.data.localizedcontent.wizardfactory)<br>
Implements [IWizardFactory](./jlw.data.localizedcontent.iwizardfactory)

## Properties

### **FormData**

Gets or sets the form data.

```csharp
public object FormData { get; set; }
```

#### Property Value

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The form data.

## Constructors

### **WizardFactory(IWizardFactoryRepository)**

Initializes a new instance of the [WizardFactory](./jlw.data.localizedcontent.wizardfactory) class.

```csharp
public WizardFactory(IWizardFactoryRepository repository)
```

#### Parameters

`repository` [IWizardFactoryRepository](./jlw.data.localizedcontent.iwizardfactoryrepository)<br>
The repository.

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

### **CreateWizardContentEmail(String, String, Object)**



```csharp
public WizardContentEmail CreateWizardContentEmail(string groupKey, string parentKey, object formData)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`parentKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`formData` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[WizardContentEmail](./jlw.data.localizedcontent.wizardcontentemail)<br>

### **AddEmbeddedForm(String, IWizardContent, IEnumerable&lt;WizardContentField&gt;, Boolean, Boolean)**

Adds the embedded form.

```csharp
public void AddEmbeddedForm(string key, IWizardContent content, IEnumerable<WizardContentField> extraFields, bool isDisabled, bool hasEditButton)
```

#### Parameters

`key` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The key.

`content` [IWizardContent](./jlw.data.localizedcontent.iwizardcontent)<br>
The content.

`extraFields` [IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The extra fields.

`isDisabled` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if set to true [is disabled].

`hasEditButton` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if set to true [has edit button].

### **CreateWizardFormData(String, IEnumerable&lt;WizardContentField&gt;, WizardButtonData)**

Creates the wizard form data.

```csharp
public WizardFormData CreateWizardFormData(string formKey, IEnumerable<WizardContentField> fieldData, WizardButtonData editButton)
```

#### Parameters

`formKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The form key.

`fieldData` [IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
The field data.

`editButton` [WizardButtonData](./jlw.data.localizedcontent.wizardbuttondata)<br>
The edit button.

#### Returns

[WizardFormData](./jlw.data.localizedcontent.wizardformdata)<br>
WizardFormData.

---

[`< Back`](./)
