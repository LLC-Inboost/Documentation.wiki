динамічна властивість для правої панелі конструктора боту
![блоки вибору](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/selectionBocks.jpg?raw=true)
![інпут + блок вибору](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/input+date-timePicker.jpg)
![типи інпутів](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/inputs.jpg)
## JSON

```json
{
    "caption": [
        {"lang": "UA", "value": ""},
        {"lang": "RU", "value": ""},
        {"lang": "EN", "value": ""}
    ],
    "placeholders": {
        "firstDate": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
        "secondDate": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
        "firstTime": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
        "secondTime": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
    },
    "labels": {
        "firstDate": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
        "secondDate": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
        "firstTime": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
        "secondTime": [
            {"lang": "UA", "value": ""},
            {"lang": "RU", "value": ""},
            {"lang": "EN", "value": ""}
        ],
    },


    "property": "propertyName",
    "type": "DatePicker",
    "enabledRange": {
        "maxDate": "2023-09-01",
        "minDate": "2023-09-01",
    },
    "mode": "onlyDate",
    "defaultValue": "2023-09-01",
    "validation": {
        "maxDate": "2023-09-01",
        "minDate": "2023-09-01",
        "warningMessages": {
            "date": [
                {"lang": "UA", "value": ""},
                {"lang": "RU", "value": ""},
                {"lang": "EN", "value": ""}
            ]
        }
    },
    "visibilityRules": {


    }
}
```
## caption ### _completed_
загальний заголовок динамічної властивості

## placeholders ### _completed_
плейсхолдери для інпутів всіх блоків   
по дефотлу (якщо не передавати жодні) для дати: `12.05.2023` та для часу:  `15:47`
```typescript
{
    placeholders?: {
        firstDate?: string;
        firstTime?: string;
        secondDate?: string;
        secondTime?: string;
    };
}
```
## labels ### _completed_
заголовки для інпутів всіх блоків 
по дефотлу відсутні

![заголовки і плейсхолдери](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/titles.jpg)


## enabledRange ### _completed_
задає проміжок дат в межах якого дати календарика клікабельні (не дає вибрати поза проміжком maxDate minDate) 
 
Може приймати:  
- дату у форматі "2023-10-17"
- "any" будь-яка дата початку чи кінця
- "now" сьогоднішня дата  


Наприклад:  
1. клікабельні дати від 2023-10-15 до 2023-10-19 включно  
```
enabledRange: {
    minDate:"2023-10-15",
    maxDate:"2023-10-19"
}
```
2. клікабельні дати від теперішньої до 2023-10-19 включно  
```
enabledRange: {
    minDate:"now",
    maxDate:"2023-10-19"
}
```
3. клікабельні дати всі від 2023-10-15 включно    
```
enabledRange: {
    minDate:"2023-10-15",
    maxDate:"any"
}
```
4. клікабельні дати всі від сьогоднішньої
```
enabledRange: {
    minDate:"now",
    maxDate:"any"
}
```


## validation (maxDate minDate) ### _in progress_
валідує вибране значення і виводить сповіщення про відхилення (дає можливість вибрати будь-яке значення, виведе червону рамку і сповіщення під нею у разі відхилень)
формат або "2023-09-01T07:36" або "2023-09-01"
всі інші валідації відповідно до [dynamicValidation](https://docs.google.com/document/d/1u4lLZaTTvwPNFXAzuEwBeBkb5cTFIJXJG6ogHHsD2uw/edit)

## mode types ### _completed_
```
'onlyDate'
'onlyTime'
'dateWithTime'
'twoDates'
'twoTimes'
'twoDatesWithTime'
```

```"mode": "onlyDate"```  
"propertyName": "2023-09-01"  
![тільки дата](./images/dynamicProperties/datePicker/onlyDate.png.jpg)

```"mode": "onlyTime"```  
"propertyName": "07:36"  
![тільки час](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/onlyTime.png.jpg)


```"mode": "dateWithTime"```  
"propertyName": "2023-09-01T07:36"  
![дата з часом](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/dateWithTime.png.jpg)


```"mode": "twoDates"```  
"propertyName": ["2023-09-01","2023-09-09"]  
![дві дати](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/twoDates.png.jpg)


```"mode": "twoTimes"```  
"propertyName": ["07:35","07:36"]  
![два вироби часу](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/twoTimes.png.jpg)


```"mode": "twoDatesWithTime"```  
"propertyName": ["2023-09-01T07:35","2023-09-09T07:36"]  
![дві дати з часом](https://github.com/LLC-Inboost/Documentation/blob/main/images/dynamicProperties/datePicker/twoDatesWithTime.jpg)


## defaultValue ### _completed_
повинне бути задано відповідним форматом залежно від mode

```json
"defaultValue": "2023-09-01"
"defaultValue": "07:36"
"defaultValue": "2023-09-01T07:36"
"defaultValue": ["2023-09-01","2023-09-09"]
"defaultValue": ["07:35","07:36"]
"defaultValue": ["2023-09-01T07:35","2023-09-09T07:36"]
```
