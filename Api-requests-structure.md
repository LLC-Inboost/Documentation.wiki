# Структура АРІ запитів для динамічних властивостей

## Місце застосування
- SelectWithApiRequest property
- InputWithApiRequest inclusion in steps property

## Типи використовуватих запитів 
- отримати список (listUrl)
- відредагувати елемент списку (editUrl)
- отримати елемент списку (elementUrl)  

InputWithApiRequest потребує listUrl та editUrl

SelectWithApiRequest потребує elementUrl та editUrl

## Отримати список (listUrl)

### Рядок запиту (Request URL)
Приклад повного рядка запиту:  
```https://portal.inboost.ai/wapi/GetContainers```    
статична частина залежно від порталу:  
```https://***.inboost.ai/wapi/```  
динамічна частина (зазначається властивостю property):    
```"listUrl": "GetContainers"```

### Method
POST (логічніше було б GET)
### Payload
```
"data":"{ 
	"Lang": "UA" 
	"Filters": [{
		"property": "connectedProperty", 
		"opr": "Equals", 
		"filterValue": “id-of-connectedProperty-from-config" 
	}]
}"
```

де:  
"Lang" - мова інтерфейсу (отримується автоматично зі стору/слайсу)  
"Filters" - блок, який звужує параметри запиту. Передається в тілі запиту за одночасних двох умов: якщо передано назву властивості попереднього кроку (connectedProperty) від якого залежить фільтрація даного запиту і якщо користувач здійснив запис даних в конфіг

### Response
щоб список був спийнятий для відображення в SelectWithApiRequest property, потрібно надати масив з елементами наступної структури:
```
{
    "Id":"string",
    "Value":"string"
}
```

### Властивості, які потрібно задати в property
"listUrl": "GetStages" (required)  
"connectedProperty": "containerId"


## Відредагувати елемент списку (editUrl)
використовується в прив'язці з 

### Рядок запиту (Request URL)
Приклад повного рядка запиту:  
```https://portal.inboost.ai/wapi/EditContainers```    
статична частина залежно від порталу:  
```https://***.inboost.ai/wapi/```  
у властивості property зазначається динамічна частина:    
```"listUrl": "EditContainers"```

### Method
POST
### Payload
```
"data":"{ 
	"model": { 
        "Id": "6a9ace20-e354-4dc3-bab5-17e5fa1e3fb5",
        "property": "newPropertyValue", 
        "Action":"Update" 
    }
}"
```

де:  
"Id" - ідентифікатор об'єкту  
"property" - назва властивості, для якої був отриманий список в SelectWithApiRequest і за яким здійснений вибір 1 варіанту і запис в конфіг  
"newPropertyValue" - нове значення
"Action" - один з трьох типів дій: "Add", "Update", "Delete"

### Response
щоб список був спийнятий для відображення в SelectWithApiRequest property, потрібно надати масив з елементами наступної структури:
```
{
    "Id":"string",
    "Value":"string"
}
```

### Властивості, які потрібно задати в property
"editUrl": "AddOrUpdateOrDeleteStage" (required)