[`< Back`](./)

---

# WizardFactoryRepository

Namespace: Jlw.Data.LocalizedContent

Class WizardFactoryRepository.
 Implements the Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent.LocalizedContentField}
 Implements the [IWizardFactoryRepository](./jlw.data.localizedcontent.iwizardfactoryrepository)

```csharp
public class WizardFactoryRepository : Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7837.28929, Culture=neutral, PublicKeyToken=null],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7837.28929, Culture=neutral, PublicKeyToken=null]], Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7837.28929, Culture=neutral, PublicKeyToken=null],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=1.1.7837.28929, Culture=neutral, PublicKeyToken=null]], IWizardFactoryRepository
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt; → [WizardFactoryRepository](./jlw.data.localizedcontent.wizardfactoryrepository)<br>
Implements IModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt;, [IWizardFactoryRepository](./jlw.data.localizedcontent.iwizardfactoryrepository)

## Constructors

### **WizardFactoryRepository(IModularDbClient, String)**

Initializes a new instance of the [WizardFactoryRepository](./jlw.data.localizedcontent.wizardfactoryrepository) class.

```csharp
public WizardFactoryRepository(IModularDbClient dbClient, string connString)
```

#### Parameters

`dbClient` IModularDbClient<br>
The database client.

`connString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The connection string.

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
