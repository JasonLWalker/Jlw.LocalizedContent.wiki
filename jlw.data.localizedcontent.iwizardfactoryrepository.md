[`< Back`](./)

---

# IWizardFactoryRepository

Namespace: Jlw.Data.LocalizedContent

Interface IWizardFactoryRepository
 Implements the Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent.LocalizedContentField}

```csharp
public interface IWizardFactoryRepository : Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7837.28929, Culture=neutral, PublicKeyToken=null],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7837.28929, Culture=neutral, PublicKeyToken=null]]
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
