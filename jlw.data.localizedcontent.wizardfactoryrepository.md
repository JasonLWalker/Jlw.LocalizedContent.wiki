[`< Back`](./)

---

# WizardFactoryRepository

Namespace: Jlw.Data.LocalizedContent



```csharp
public class WizardFactoryRepository : Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7831.29451, Culture=neutral, PublicKeyToken=null],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7831.29451, Culture=neutral, PublicKeyToken=null]], Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7831.29451, Culture=neutral, PublicKeyToken=null],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7831.29451, Culture=neutral, PublicKeyToken=null]], IWizardFactoryRepository
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt; → [WizardFactoryRepository](./jlw.data.localizedcontent.wizardfactoryrepository)<br>
Implements IModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt;, [IWizardFactoryRepository](./jlw.data.localizedcontent.iwizardfactoryrepository)

## Constructors

### **WizardFactoryRepository(IModularDbClient, String)**



```csharp
public WizardFactoryRepository(IModularDbClient dbClient, string connString)
```

#### Parameters

`dbClient` IModularDbClient<br>

`connString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **GetFieldData(String)**



```csharp
public IEnumerable<WizardContentField> GetFieldData(string groupKey)
```

#### Parameters

`groupKey` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[IEnumerable&lt;WizardContentField&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>

---

[`< Back`](./)
