# RequestPayload model
Describes request payload model with a JSON template for requests.

_❗❗❗ Important ❗❗❗: Filters and sorting apply only by result-model properties, which requires applying EXACT property name. If result-model contains nested objects like operator in provided example, you should provide full path to the property._

e.g. There is nested property UserName in User. We should provide User.UserName (FULL PATH) to the property.

_Key chapters:_
* [Pagination info](https://github.com/LLC-Inboost/Documentation/wiki/API-RequestPayload-standard#pagination-info)
* [Filters](https://github.com/LLC-Inboost/Documentation/wiki/API-RequestPayload-standard/#filters)
* [Sort](https://github.com/LLC-Inboost/Documentation/wiki/API-RequestPayload-standard/#sort)
* [Filter SQL operator](https://github.com/LLC-Inboost/Documentation/wiki/API-RequestPayload-standard/#filtersqloperator)

## Code model

```cs
public class RequestPayload
{
    [SwaggerSchema(
        Title = "Multi-field search value",
        Description = "Searching for entity that contains passed value in one of its fields")]
    [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
    public string? SearchString { get; set; } // I hope to be removed 😡
    [SwaggerSchema(
        Title = "Pagination",
        Description = "Pagination settings for the data")]
    public PaginationInfo? Pagination { get; set; }

    [SwaggerSchema(
        Title = "Filters",
        Description = "Filters that can be applied to narrow down the data")]
    [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
    public List<FilterInfo>? Filters { get; set; }

    [SwaggerSchema(
        Title = "Sort",
        Description = "Defines the sorting criteria for the data")]
    public SortInfo? Sort { get; set; }

    [SwaggerSchema(
               Title = "FilterSqlOperator",
                      Description = "Defines the operator for combining filters in SQL query")]
    public FilterSqlOperatorEnum FilterSqlOperator { get; set; } = FilterSqlOperatorEnum.And;
}
```

## JSON template

```json
{
  "pagination": {
    "typePagination": "InfiniteScroll",
    "offset": 0,
    "limit": 30
  },
  "filters": [
  ],
  "sort": {
    "typeSorting": "Desc",
    "columnName": "PROPERTY_NAME_PLACEHOLDER"
  },
  "filterSqlOperator": "And"
}
```


# Key properties walkthrough

## Pagination info
Represents pagination info with two types of paging: **InfiniteScroll, Regular**

**Regular**: Represents paged-base paging where CurrentPage represents current page, and MaxPerPage represents how many elements would be displayed per page.

**InfiniteScroll**: Represents list-based paging where Offset is count of elements to skip, and Limit is total count that would be taken.

Code model:

```cs
public class PaginationInfo
{
    private int? _offset;
    private int? _limit;
    private int? _maxPerPage;

    [JsonConverter(typeof(StringEnumConverter))]
    public TypePaginationEnum TypePagination { get; set; }

    [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
    [SwaggerSchema(
        Title = "Current page",
        Description = "The current page number of the paginated data. Regular type only.")]
    public int? CurrentPage { get; set; } = 1;

    [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
    [SwaggerSchema(
        Title = "Maximum items per page",
        Description = "The maximum number of items per page for pagination. Regular type only.")]
    public int? MaxPerPage
    {
        get => _maxPerPage is not 0 || _maxPerPage is not null ? _maxPerPage : _limit;
        set => _maxPerPage = value;
    }

    [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
    [SwaggerSchema(
            Title = "Offset",
            Description = "The offset from which to start fetching data. InfiniteScroll type only.")]
    public int? Offset
    {
        get
        {
            if (_maxPerPage == 0 || _maxPerPage == null)
            {
                if (_limit != null && _offset == null)
                {
                    _offset = 0;
                }
                return _offset;
            }
            else
            {
                var pageNumber = CurrentPage < 1 ? 1 : CurrentPage;
                var offset = (pageNumber - 1) * MaxPerPage;
                return offset;
            }
        }
        set => _offset = value;
    }

    [JsonProperty(NullValueHandling = NullValueHandling.Ignore)]
    [SwaggerSchema(
        Title = "Limit",
        Description = "The limit on the number of items to fetch. InfiniteScroll type only.")]
    public int? Limit
    {
        get
        {
            if (MaxPerPage == 0 || MaxPerPage == null)
            {
                if (_limit == null && _offset != null)
                {
                    _limit = 100;
                }
                return _limit;
            }
            else
            {
                return MaxPerPage;
            }
        }
        set => _limit = value;
    }
}
```

Examples:

```json
    "pagination": {
        "typePagination": "InfiniteScroll",
        "offset": 0,
        "limit": 100
    },
```

***

```json
    "pagination": {
        "typePagination": "Regular",
        "currentPage": 0,
        "maxPerPage": 50
    }
```

## Filters
Represents list of filter models that describes which type, property and operator we should use to filter data.

❗❗❗ Important: For filter operators "IsNull" or "IsNotNull" - we shall pass OBJECT like nested or global
f.e. If we want to check if operator is null in ChatSession - we pass
```json
{
    "property": "operator",
    "opr": "IsNull"
}    
```

Code model:
```cs
public class FilterInfo
{
    [SwaggerSchema(
        Title = "Property or column name",
        Description = "Property or column that you need to filter, for example: \"CreatedAt\"")]
    public string Property { get; set; }

    [JsonProperty("opr")]
    [JsonConverter(typeof(StringEnumConverter))]
    public FilterOperatorEnum Operator { get; set; }

    [SwaggerSchema(
        Title = "Filter value",
        Description = "The value used for filtering data, for example: \"2023-12-15\"")]
    public object FilterValue { get; set; }

    public FilterInfo()
    {
        
    }

    public FilterInfo(string property, FilterOperatorEnum operatorEnum, object filterValue)
    {
        Property = property;
        Operator = operatorEnum;
        FilterValue = filterValue;
    }
}
```

Examples:

Result model:
```json
    {
      "sessionUrl": "https://mhp.inboost.ai:5053/api/Chat/Session/1",
      "isOperatorConnected": true,
      "isChatRated": true,
      "isMissedChat": false,
      "sessionId": 1,
      "dateInitiation": "2023-11-03T10:00:00",
      "dateStartChat": "2023-11-03T10:10:00",
      "dateClosedChat": "2023-11-03T10:30:00",
      "user": {
        "userName": "Ибрагим",
        "lastName": null,
        "userPhoneNumber": "380598166492"
      },
      "operator": {
        "userName": "Taras",
        "lastName": "Petlyura",
        "userPhoneNumber": "380683801661"
      },
      "chatInfo": {
        "operatorScore": 10,
        "scoreTitle": "Задоволений",
        "messagesCount": 100,
        "userWaitingTime": 1221,
        "durationTime": 0,
        "averageOperatorAnswerTime": 10
      },
      "tags": null
    }
```

E.g. We want to filter by operator's userPhoneNumber:
```json
    {
      "property": "operator.UserPhoneNumber",
      "opr": "Equals",
      "filterValue": "380683801661"
    }
```

***

E.g. We want to filter by chat session Id:
```json
    {
      "property": "sessionId",
      "opr": "Equals",
      "filterValue": "1"
    }
```

***

All these filters may be applied in 'filters' list:

```json
    "filters": [
        {
            "property": "sessionId",
            "opr": "Equals",
            "filterValue": "1"
        },
        {
            "property": "operator.UserPhoneNumber",
            "opr": "Equals",
            "filterValue": "380683801661"
        }
    ],
```

## Sort
Defines the sorting criteria for the data. Applies to all the available properties provided in result-model.

Sorting has two types: **Ascending** ('Asc'), **Descending** ('Desc')

Code model:
```cs
public class SortInfo
{
    [JsonConverter(typeof(StringEnumConverter))]
    public TypeSortingEnum TypeSorting { get; set; }

    [SwaggerSchema(
        Title = "Column name",
        Description = "The column by which the data should be sorted")]
    public string ColumnName { get; set; }

    public SortInfo()
    {
        
    }
    
    public SortInfo(TypeSortingEnum typeSorting, string columnName)
    {
        TypeSorting = typeSorting;
        ColumnName = columnName;
    }
}
```

Examples:

Result model:
```json
    {
      "sessionUrl": "https://mhp.inboost.ai:5053/api/Chat/Session/1",
      "isOperatorConnected": true,
      "isChatRated": true,
      "isMissedChat": false,
      "sessionId": 1,
      "dateInitiation": "2023-11-03T10:00:00",
      "dateStartChat": "2023-11-03T10:10:00",
      "dateClosedChat": "2023-11-03T10:30:00",
      "user": {
        "userName": "Ибрагим",
        "lastName": null,
        "userPhoneNumber": "380598166492"
      },
      "operator": {
        "userName": "Taras",
        "lastName": "Petlyura",
        "userPhoneNumber": "380683801661"
      },
      "chatInfo": {
        "operatorScore": 10,
        "scoreTitle": "Задоволений",
        "messagesCount": 100,
        "userWaitingTime": 1221,
        "durationTime": 0,
        "averageOperatorAnswerTime": 10
      },
      "tags": null
    }
```

E.g. We want to sort by date closed chat:
```json
    "sort": {
        "typeSorting": "Asc",
        "columnName": "dateClosedChat"
    }
```

***

```json
    "sort": {
        "typeSorting": "Desc",
        "columnName": "dateClosedChat"
    }
```

E.g. We want to sort by nested property name:
```json
    "sort": {
        "typeSorting": "Asc",
        "columnName": "user.UserName"
    }
```

## FilterSqlOperator
Defines SQL filter union operator. Contains two types: **And**, **Or**

E.g. Filters: 
```json
    "filters": [
        {
            "property": "sessionId",
            "opr": "Equals",
            "filterValue": "1"
        },
        {
            "property": "operator.UserPhoneNumber",
            "opr": "Equals",
            "filterValue": "380683801661"
        }
    ],
```

***

With **And**:
```json
    "filterSqlOperator": "And"
```

Would translate filter into:
```
sessionId == 1 && operator.UserPhoneNumber == '380683801661'
```

```sql
WHERE SessionId = 1 AND operatorUserPhoneNumber = '380683801661'
```

***

With **Or**:
```json
    "filterSqlOperator": "Or"
```

Would translate filter into:
```
sessionId == 1 || operator.UserPhoneNumber == '380683801661'
```

```sql
WHERE SessionId = 1 OR operatorUserPhoneNumber = '380683801661'
```