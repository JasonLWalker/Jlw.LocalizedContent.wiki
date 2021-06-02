[`< Back`](./)

---

# IWizardFactoryRepository

Namespace: Jlw.Data.LocalizedContent



```csharp
public interface IWizardFactoryRepository : Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=1.0.7823.29101, Culture=neutral, PublicKeyToken=null],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=1.0.7823.29101, Culture=neutral, PublicKeyToken=null]]
```

Implements IModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt;

## Methods

### **GetFieldData(String)**



```csharp
IEnumerable<WizardContentField> GetFieldData(string groupKey)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)
