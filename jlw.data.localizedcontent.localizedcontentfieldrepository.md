[`< Back`](./)

---

# LocalizedContentFieldRepository

Namespace: Jlw.Data.LocalizedContent

Class LocalizedContentFieldRepository.
 Implements the Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase{Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent.LocalizedContentField}
 Implements the [ILocalizedContentFieldRepository](./jlw.data.localizedcontent.ilocalizedcontentfieldrepository)

```csharp
public class LocalizedContentFieldRepository : Jlw.Utilities.Data.DbUtility.ModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], Jlw.Utilities.Data.DbUtility.IModularDataRepositoryBase`2[[Jlw.Data.LocalizedContent.ILocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e],[Jlw.Data.LocalizedContent.LocalizedContentField, Jlw.Data.LocalizedContent, Version=0.0.0.1, Culture=neutral, PublicKeyToken=af4084084e118e9e]], ILocalizedContentFieldRepository
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → ModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt; → [LocalizedContentFieldRepository](./jlw.data.localizedcontent.localizedcontentfieldrepository)<br>
Implements IModularDataRepositoryBase&lt;ILocalizedContentField, LocalizedContentField&gt;, [ILocalizedContentFieldRepository](./jlw.data.localizedcontent.ilocalizedcontentfieldrepository)

## Constructors

### **LocalizedContentFieldRepository(IModularDbClient, String)**

Initializes a new instance of the [LocalizedContentFieldRepository](./jlw.data.localizedcontent.localizedcontentfieldrepository) class.

```csharp
public LocalizedContentFieldRepository(IModularDbClient dbClient, string connString)
```

#### Parameters

`dbClient` IModularDbClient<br>
The database client.

`connString` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The connection string.

## Methods

### **GetParamsForSql(ILocalizedContentField, String)**

Gets the parameters for SQL.

```csharp
protected IEnumerable<KeyValuePair<string, object>> GetParamsForSql(ILocalizedContentField o, string sSql)
```

#### Parameters

`o` [ILocalizedContentField](./jlw.data.localizedcontent.ilocalizedcontentfield)<br>
The o.

`sSql` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The s SQL.

#### Returns

[IEnumerable&lt;KeyValuePair&lt;String, Object&gt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1)<br>
IEnumerable<KeyValuePair<System.String, System.Object>>.

#### Exceptions

[NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/system.notimplementedexception)<br>
The method {typename}.{m.Name}({DataUtility.GetTypeArgs(m.GetParameters().Select(p => p.ParameterType).ToArray())}) is not implemented at this time.

### **GetDataTableList(LocalizedContentFieldDataTablesInput)**



```csharp
public object GetDataTableList(LocalizedContentFieldDataTablesInput o)
```

#### Parameters

`o` [LocalizedContentFieldDataTablesInput](./jlw.data.localizedcontent.localizedcontentfielddatatablesinput)<br>

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

---

[`< Back`](./)
