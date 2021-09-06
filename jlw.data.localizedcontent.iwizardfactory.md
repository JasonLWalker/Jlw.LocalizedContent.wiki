[`< Back`](./)

---

# IWizardFactory

Namespace: Jlw.Data.LocalizedContent

Interface IWizardFactory

```csharp
public interface IWizardFactory
```

## Methods

### **CreateWizardContent(String, Object)**

Creates the content of the wizard.

```csharp
IWizardContent CreateWizardContent(string groupKey, object formData)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

`formData` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The form data.

#### Returns

[IWizardContent](./jlw.data.localizedcontent.iwizardcontent)<br>
IWizardContent.

### **CreateWizardContentEmail(String, String, Object)**



```csharp
WizardContentEmail CreateWizardContentEmail(string groupKey, string parentKey, object formData)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`parentKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

`formData` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[WizardContentEmail](./jlw.data.localizedcontent.wizardcontentemail)<br>

---

[`< Back`](./)
