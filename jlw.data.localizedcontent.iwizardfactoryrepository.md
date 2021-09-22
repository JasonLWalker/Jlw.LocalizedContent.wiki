[`< Back`](./)

---

# IWizardFactoryRepository

Namespace: Jlw.Data.LocalizedContent

Interface IWizardFactoryRepository
 Implements the Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent.LocalizedContentField}

```csharp
public interface IWizardFactoryRepository : Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]]
```

Implements IModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt;

## Methods

### **GetFieldData(String)**

Gets the field data.

```csharp
IEnumerable<WizardContentField> GetFieldData(string groupKey)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The group key.

#### Returns

[IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
IEnumerable<WizardContentField>.

---

[`< Back`](./)
