[`< Back`](./)

---

# WizardFactoryRepository

Namespace: Jlw.Data.LocalizedContent

Class WizardFactoryRepository.
 Implements the Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent.LocalizedContentField}
 Implements the [IWizardFactoryRepository](./jlw.data.localizedcontent.iwizardfactoryrepository)

```csharp
public class WizardFactoryRepository : Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], IWizardFactoryRepository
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
