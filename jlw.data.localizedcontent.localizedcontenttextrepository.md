[`< Back`](./)

---

# LocalizedContentTextRepository

Namespace: Jlw.Data.LocalizedContent

Class LocalizedContentTextRepository.
 Implements the Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedContentText, Jlw.Data.LocalizedContent.LocalizedContentText}
 Implements the [ILocalizedContentTextRepository](./jlw.data.localizedcontent.ilocalizedcontenttextrepository)

```csharp
public class LocalizedContentTextRepository : Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentText, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentText, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentText, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentText, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], ILocalizedContentTextRepository
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModularDataRepositoryBase&lt;ILocalizedContentText, LocalizedContentText&gt; → [LocalizedContentTextRepository](./jlw.data.localizedcontent.localizedcontenttextrepository)<br>
Implements IModularDataRepositoryBase&lt;ILocalizedContentText, LocalizedContentText&gt;, [ILocalizedContentTextRepository](./jlw.data.localizedcontent.ilocalizedcontenttextrepository)

## Constructors

### **LocalizedContentTextRepository(IModularDbClient, String)**

Initializes a new instance of the [LocalizedContentTextRepository](./jlw.data.localizedcontent.localizedcontenttextrepository) class.

```csharp
public LocalizedContentTextRepository(IModularDbClient dbClient, string connString)
```

#### Parameters

`dbClient` IModularDbClient<br>
The database client.

`connString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The connection string.

## Methods

### **GetParamsForSql(ILocalizedContentText, String)**

Gets the parameters for SQL.

```csharp
protected IEnumerable<KeyValuePair<string, object>> GetParamsForSql(ILocalizedContentText o, string sSql)
```

#### Parameters

`o` [ILocalizedContentText](./jlw.data.localizedcontent.ilocalizedcontenttext)<br>
The o.

`sSql` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The s SQL.

#### Returns

[IEnumerable&lt;KeyValuePair&lt;String, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
IEnumerable<KeyValuePair<System.String, System.Object>>.

#### Exceptions

[NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/system.notimplementedexception)<br>
The method {typename}.{m.Name}({DataUtility.GetTypeArgs(m.GetParameters().Select(p => p.ParameterType).ToArray())}) is not implemented at this time.

### **GetDataTableList(LocalizedContentTextDataTablesInput)**



```csharp
public object GetDataTableList(LocalizedContentTextDataTablesInput o)
```

#### Parameters

`o` [LocalizedContentTextDataTablesInput](./jlw.data.localizedcontent.localizedcontenttextdatatablesinput)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./)
