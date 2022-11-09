# <center>Модель Данных </center>

## **Нереляционная модель**

![nosql_schema](https://user-images.githubusercontent.com/54901586/200143840-19748ed3-e568-49f8-bbde-a1a28b25e4d9.png)


## Users

```ts
User {
    email: string                         //   почта пользователя 
    password: string                      //   хэш пароля 
    first_name: string                    //   имя
    last_name: string                     //   фамилия
    birth_date: number                    //   дата рождения
    sex: string                           //   пол
    role: string[]                        //   роль пользователя
    information: IAdditionalInformation   //   ссылка на дополнительную информацию
}
```
Фактический размер сущности: 

$$12Б + 61Б + 31Б + 31Б + 31Б + 8Б + 11Б + N_R*31Б + 12Б = 197 + 31*N_R, N_R - \text{количество ролей}$$

Чистый размер сущности: 

$$61Б + 31Б + 31Б + 31Б + 8Б + 11Б + N_R*31Б = 173 + 31*N_R$$


## AdditionalInformation

```ts
AdditionalInformation {                   //
    city: string                          //   город проживания 
    about: string                         //   информация "о себе"
    country: string                       //   страна проживания
    specialties: Specialty[]              //   специализации пользователя
    contacts: Contacts[]                  //   список контактов
    educations: Education[]               //   список образований
    favorites: string[]                   //   список избранных пользователей
    experiences: IExperience[]            //   список проектов (опыт работы)
    languages: string[]                   //   список языков
    skills: string[]                      //   список навыков
}


// sub-document
Specialty {
    direction: string                     //   направление специальности
    level: string                         //   уровень специальности
}

// sub-document
Contacts {
    type: string                          //   тип контакта (телефон, почта, ...)
    value: string                         //   контакт пользователя
}

```

Фактический размер сущности: 

$$12Б + 61Б + 256Б + 61Б + N_S * (61Б + 30Б) + N_C * (31Б + 120Б) + N_E * 12Б + N_F * 12Б + N_{Ex} * 12Б + N_{Lang} * 21Б + N_{Sk} * 31Б =$$ 

$$= 390 + 91*N_S + 151 * N_C + 12*(N_E + N_F + N_{Ex}) + N_{Lang} * 21Б + N_{Sk} * 31Б, N_S - \text {количество специализаций}, N_C - \text {количество контактов},$$ 

$$N_E - \text {количество образований}, N_F - \text {количество избранных}, N_{Ex} - \text {количество проектов}, N_{Lang} - \text {количество языков}, N_{Sk} - \text {количество навыков}$$

Чистый размер сущности: 

$61Б + 256Б + 61Б + N_S * (61Б + 30Б) + N_C * (31Б + 120Б) + N_{Lang} * 21Б + N_{Sk} * 31Б = 378 + 91*N_S + 151 * N_C + N_{Lang} * 21Б + N_{Sk} * 31Б$ 


## Experience

```ts
Experience {                              //
    company: string                       //   название компании, в которой
                                          //   работал пользователь (если это не 
                                          //   личный проект)
    project_name: string                  //   название проекта
    position_in_project: string           //   должность пользователя в проекте
    description: string                   //   описание проекта
    start: number                         //   дата начала работы над проектом 
    end: number                           //   дата конца работы над проектом 
    links: string[]                       //   ссылки на проект
    tech_stack: string[]                  //   технологический стек проекта
}

```

Фактический размер сущности: 

$12Б + 256Б + 61Б + 256Б + 8Б + 8Б + N_L * 256Б + N_{TS} * 30Б = 601Б + N_L * 256Б + N_{TS} * 30Б,  N_L - \text {количество ссылок}, N_{TS} - \text {количество технологий}$ 

Чистый размер сущности: 

$256Б + 61Б + 256Б + 8Б + 8Б + N_L * 256Б + N_{TS} * 30Б = 589Б + N_L * 256Б + N_{TS} * 30Б$ 


## Education

```ts
Education {                              
    name: string                          //    название учебного заведения
    type: string                          //    тип учебного заведения
    specialization: string                //    специальность
    level: string                         //    уровень
    start: number                         //    дата начало обучения
    finish: number                        //    дата окончания обучения
}
```

Фактический размер сущности: 

$12Б + 256Б + 61Б + 121Б + 31Б + 8Б + 8Б = 497Б$ 

Чистый размер сущности: 

$256Б + 61Б + 121Б + 31Б + 8Б + 8Б = 485Б$ 


---

## Оценка удельного объема информации, хранимой в модели

$U$ - число пользователей

$AI$ - число дополнительной информации

$Exp$ - число проектов

$Edu$ - число образований

Зависимость параметров от числа пользователей: 

$AI = U, Exp = 5U, Edu = U$

Для расчета будем использовать средние значения переменных:

$N_R = 1$

$N_S = 1$

$N_C = 5$

$N_E = 1$

$N_F = 0$

$N_{Lang} = 5$

$N_{Sk} = 15$

$N_{Ex} = 5$

$N_L = 1$

$N_{TS} = 8$

### Чистый объем

$S_{Clean} = U * S_{User} + AI * S_{AdditionalInformation} + Exp * S_{Experience} + Edu * S_{Education} = U * 204 + 5U * 1794 + U * 1085 + U * 485 = 10744U$

$S_{User} = 173 + 31*N_R = 204Б$

$S_{AdditionalInformation} = 378 + 91*N_S + 151 * N_C + N_{Lang} * 21Б + N_{Sk} * 31Б = 1794Б$

$S_{Experience} = 589Б + N_L * 256Б + N_{TS} * 30Б = 1085Б$

$S_{Education} = 485Б$

### Фактический объем

$S_{Fact} = U * S_{User} + AI * S_{AdditionalInformation} + Exp * S_{Experience} + Edu * S_{Education} = U * 228 + 5U * 1878 + U * 1097 + U * 497 = 11212U$

$S_{User} = 197 + 31*N_R = 228Б$

$S_{AdditionalInformation} = 390 + 91*N_S + 151 * N_C + 12*(N_E + N_F + N_{Ex}) + N_{Lang} * 21Б + N_{Sk} * 31Б = 1878Б$

$S_{Experience} = 601Б + N_L * 256Б + N_{TS} * 30Б = 1097Б$

$S_{Education} = 497Б$

---

## Избыточность модели

$${{S_{Fact}}\over{S_{Clean}}} = {{11212U}\over{10744U}} = 1.04$$

---

## Направление роста модели при увеличении количества объектов каждой сущности

Рост модели линейный

---


## Запросы к модели, с помощью которых реализуются сценарии использования


1. Поиск людей, у которых в списке языков программирования указан 'C++'

```js
await UsersModel.aggregate([
        {
          $lookup: {
            from: "additionalinformations",
            localField: "information",
            foreignField: "_id",
            as: "information",
          },
        },
        {
          $match: { "information.languages": { $in: ["C++"] } }
        },
      ])
```
Ответ:

```json
[
  {
    "_id": "6366af384567ca6adf27b838",
    "email": "test@email.com",
    "password": "123456789",
    "first_name": "иван",
    "last_name": "иванов",
    "birth_date": 21546464,
    "sex": "MALE",
    "role": [
      "USER"
    ],
    "information": [
      {
        "_id": "6366b3964567ca6adf27b841",
        "country": "Russia",
        "city": "St.Petersburg",
        "specialties": [
          {
            "direction": "Backend",
            "level": "senior"
          }
        ],
        "contacts": [
          {
            "type": "PHONE",
            "value": "012 345 67 89"
          },
          {
            "type": "TELEGRAM",
            "value": "012 345 67 89"
          }
        ],
        "about": "bla bla-bla",
        "experiences": [
          "6366b6454567ca6adf27b84b",
          "6366b6674567ca6adf27b84c"
        ],
        "education": [
          "6366b45d4567ca6adf27b848"
        ],
        "languages": [
          "JavaScript",
          "TypeScript",
          "Python",
          "C++",
          "Java"
        ],
        "skills": [
          "Git",
          "express",
          "mongodb",
          "MySql",
          "Nestjs",
          "CI/CD",
          "docker",
          "kubernetes"
        ]
      }
    ]
  }
]
```
Количество запросов: 1

Задействовано коллекций: 2

2. Просмотр статистики - количество человек, обладающих навыком 'Git'

```js
await UsersModel.aggregate([
        {
          $lookup: {
            from: "additionalinformations",
            localField: "information",
            foreignField: "_id",
            as: "information",
          },
        },
        {
          $match: {
            "information.skills": { $in: ["Git"] },
          },
        },
        {
          $count: "count",
        },
      ])
```

Ответ:

```json
[
  {
    "count": 2
  }
]
```
Количество запросов: 1

Задействовано коллекций: 2

3. Добавление нового опыта работы

```ts
const user = await UsersModel.findOne({
  email: "test@email.com",
}).exec();

await AdditionalInformationModel.findById(user.information);

const experience = new ExperiencesModel({
  company: "mail.ru",
  project_name: "аля супер проект",
  position_in_project: "junior frontend developer",
  start: new Date("01.01.2020").getTime(),
  end: new Date("01.01.2021").getTime(),
  description: "...",
  links: [],
  tech_stack: ["React", "TypeScript", "Mongodb", "docker"],
});

await AdditionalInformationModel.findByIdAndUpdate(user.information, {
  $push: { experiences: experience._id },
}).exec();
```

Ответ:

```json
{
  "company": "mail.ru",
  "project_name": "аля супер проект",
  "position_in_project": "junior frontend developer",
  "description": "...",
  "start": 1577826000000,
  "end": 1609448400000,
  "links": [],
  "tech_stack": [
    "React",
    "TypeScript",
    "Mongodb",
    "docker"
  ],
  "_id": "6366d4c7a54b9069d81fc42d",
  "__v": 0
}
```

Количество запросов: 4

Задействовано коллекций: 2

---

## Примеры хранения записей для одного пользователя 

Коллекция User:

![пример хранения user](https://user-images.githubusercontent.com/54901586/200859734-e75d0560-d456-4ead-9c54-4e03b53125cf.jpg)

Коллекция AdditionalInformation:

![пример хранения add information](https://user-images.githubusercontent.com/54901586/200859781-2cb15920-6a52-4fad-a890-71acd1ad3385.jpg)

Коллекция Education:

![пример хранения education](https://user-images.githubusercontent.com/54901586/200859818-b06053e2-2ba1-4fa6-aca8-646a973e207e.jpg)

Коллекция Experience:

![пример хранения experience](https://user-images.githubusercontent.com/54901586/200860387-f8e93c36-2edd-4b2e-b692-6cbdab5cc84e.jpg)

---

## **Реляционная модель**

![sql](https://user-images.githubusercontent.com/54901586/200144099-89fb93c0-f2bf-4cb2-ac2f-8eb2e268a583.png)

## Users

```SQL
Table Users  {
  id int          /*  */
  email varchar(60)              
  password varchar(30)          
  first_name varchar(30)           
  last_name varchar(30)
  birth_date int
  sex varchar(10)
  information_id int
}
```
Фактический размер:

4 + (2 + 60) + (2 + 30) + (2 + 30) + (2 + 30) + 4 + (2 + 10) + 4 = 182Б

Чистый размер:

(2 + 60) + (2 + 30) + (2 + 30) + (2 + 30) + 4 + (2 + 10) = 174Б

## Users_Contacts

```SQL
Table Users_Contacts {
  id int          
  user_id int 
  contact_id int 
}
```
Фактический размер:

4 + 4 + 4 = 12Б

## Contacts

```SQL
Table Contacts {
  id int 
  type varchar(30)
  value varchar(30)
}
```
Фактический размер:

4 + 2 + 30 + 2 + 30 = 68Б

Чистый размер: 

2 + 30 + 2 + 30 = 64Б

## Information

```SQL
Table Information
{
  id int  
  country char(60)
  city char(60)
  about text
}
```

Фактический размер:

4 + 60 + 60 + (255 + 4) = 383Б

Чистый размер: 

60 + 60 + (255 + 4) = 379Б

## Experiences

```SQL
Table Experiences
{
  id int 
  company text
  project_name text
  position_in_project char(60)
  start int
  end int
  description text
}
```

Фактический размер:

4 + (255 + 4)*3 + 60 + 4 + 4 = 849Б

Чистый размер: 

845Б

## Users_Experiences

```SQL
Table Users_Experiences 
{ 
  id int 
  user_id int 
  experience_id int 
}
```
Фактический размер:

4 + 4 + 4 = 12Б

## Specialty

```SQL
Table Specialty
{
  id int 
  direction char(60)
  level char(30)
}
```

Фактический размер:

30 + 60 + 4 = 94Б

Чистый размер: 

90Б


## Users_Specialty

```SQL
Table Users_Specialty 
{ 
  id int 
  user_id int 
  specialty_id int 
}
```
Фактический размер:

4 + 4 + 4 = 12Б

## Educations

```SQL
Table Educations
{
  id int 
  name text
  type char(30)
  specialization char(120) 
  level char(30)
  start int
  finish int
}
```
Фактический размер:

4 + (4 + 255) + 30 + 120 + 30 + 4 + 4 = 451Б

Чистый размер: 

448Б

## Users_Educations

```SQL
Table Users_Educations
{
  id int 
  user_id int 
  education_id int 
}
```
Фактический размер:

4 + 4 + 4 = 12Б

## Favorites

```SQL
Table Favorites
{
  id int 
  subscriber_id int 
  user_id int 
}
```

Фактический размер:

4 + 4 + 4 = 12Б

## Roles

```SQL
Table Roles
{
  id int  
  role char(30)
}
```

Фактический размер:

4 + 30 = 34Б

Чистый размер: 

30Б

## User_Roles

```SQL
Table User_Roles
{
  id int  
  user int 
  role_id int
}
```

Фактический размер:

4 + 4 + 4 = 12Б

## Skills

```SQL
Table Skills {
  id int
  value char(30)
}
```

Фактический размер:

4 + 30 = 34Б

Чистый размер: 

30Б

## User_Skills

```SQl
Table User_Skills {
  id int
  user_id int 
  skills_id int 
}
```
Фактический размер:

4 + 4 + 4 = 12Б

## Languages

```SQL
Table Languages {
  id int
  value char(20)
}
```

Фактический размер:

4 + 20 = 24Б

Чистый размер: 

20Б

## User_Languages

```SQL
Table User_Languages {
  id int
  user_id int
  language_id int
}
```

Фактический размер:

4 + 4 + 4 = 12Б

## Experiences_Technologies

```SQL
Table Experiences_Technologies {
  id int
  experience_id int 
  technologies_id int
}
```

Фактический размер:

4 + 4 + 4 = 12Б

## Technologies

```SQL
Table Technologies {
  id int
  value char(30)
}
```

Фактический размер:

4 + 30 = 34Б

Чистый размер: 

30Б

## Оценка удельного объема информации, хранимой в модели

$U$ - число пользователей

$AI$ - число дополнительной информации

$Exp$ - число проектов пользователя

$Edu$ - число образований пользователя

$C$ - число контактов

$S$ - число специальностей пользователя

$F$ - число избранных пользователей

$UR$ - число ролей пользователя

$ULang$ - число языков пользователя

$USk$ - число навыков пользователя

$ETS$ - число технологий в проекте

Зависимость параметров от числа пользователей: 

$AI = U, Exp = 5U, Edu = U, C = 5U, S = U, F = 0U, UR = U, ULang = 5U, USk = 15U, ETS = 8 * 5U = 40U$

Следующие параметры не зависят от числа пользователей:

$R = 2$ - количество ролей

$Lang = 256$ - количество языков

$TS = 1256$ - количество технологий

$Sk = 1000$ - количество навыков

### Чистый объем

$S_{Clean} = U * S_{User} + AI * S_{Information} + Exp * S_{Experiences} + Edu * S_{Education} + C * S_{Contacts} + S * S_{Specialty} + F * S_{Favorites} + R * S_{Roles} +$
$+UR * S_{Users_Roles} + Lang * S_{Languages} + Sk * S_{Skills} + TS * S_{Technologies} = 5636U + 72860$

### Фактический объем

$S_{Fact} = U * S_{User} + AI * S_{Information} + Exp * (S_{Experiences} + S_{Users_Experiences}) + Edu * (S_{Education} + S_{Users_Education}) + C * (S_{Contacts} +$ 
$+S_{Users_Contacts}) + S * (S_{Specialty} + S_{Users_Specialty}) + F * S_{Favorites} + R * S_{Roles} + UR * S_{Users_Roles} + Lang * S_{Languages} + ULang * S_{User_Languages} +$ 

$+ Sk * S_{Skills} + USk * S_{User_Skills} + ETS * S_{Experiences_Technologies} + TS * S_{Technologies} = 6571U + 82916$

---

## Избыточность модели

$${{S_{Fact}}\over{S_{Clean}}} = {{6571U + 82916}\over{5636U + 72860}}$$

---

## Направление роста модели при увеличении количества объектов каждой сущности

Рост модели линейный

---


## Запросы к модели, с помощью которых реализуются сценарии использования

1. Поиск людей, у которых в списке языков программирования указан 'C++'

```js
SELECT 
    * 
FROM 
    users 
INNER JOIN 
    users_information
    ON users.information = users_information.information_id
    INNER JOIN 
        users_languages
        ON users_languages.user_id = user.id
        INNER JOIN 
            languages
            ON  users_languages.languages_id = languages.id
WHERE languages.value like "C++";
```

Количество запросов: 1

Задействовано таблиц: 4

2. Просмотр статистики - количество человек, обладающих навыком 'Git'

```sql
SELECT 
    count(*) 
FROM 
    users 
INNER JOIN 
    users_skills
    ON users_skills.user_id = user.id
    INNER JOIN 
        skills
        ON  users_skills.skills_id = skills.id
WHERE skills.value like "Git";
```

Количество запросов: 1

Задействовано таблиц: 3

3. Добавление нового опыта работы

```sql
DECLARE @react_id INT;
DECLARE @typescript_id INT;
DECLARE @mongodb_id INT;
DECLARE @docker_id INT;
DECLARE @experience_id INT;
DECLARE @user_id INT;

SELECT @user_id = (SELECT id FROM Users WHERE mail LIKE "test@email.com")
SELECT @react_id = (SELECT id FROM Technologies WHERE Technologies.value LIKE "React");
SELECT @typescript_id = (SELECT id FROM Technologies WHERE Technologies.value LIKE "TypeScript");
SELECT @mongodb_id = (SELECT id FROM Technologies WHERE Technologies.value LIKE "Mongodb");
SELECT @docker_id = (SELECT id FROM Technologies WHERE Technologies.value LIKE "docker");
INSERT INTO Experiences VALUES (
  "mail.ru",
  "аля супер проект",
  "junior frontend developer",
  892747298427,
  891823789793,
  "..."
);

SELECT @experience_id = (SELECT LAST_INSERT_ID() FROM Experiences);

INSERT INTO Experiences_Technologies VALUES (
  @experience_id,
  @react_id
);

INSERT INTO Experiences_Technologies VALUES (
  @experience_id,
  @typescript_id
);

INSERT INTO Experiences_Technologies VALUES (
  @experience_id,
  @mongodb_id
);

INSERT INTO Experiences_Technologies VALUES (
  @experience_id,
  @docker_id
);

INSERT INTO Users_Experiences VALUES (
  @user_id,
  @experience_id
);
```

Количество запросов: 12

Задействовано таблиц: 4

---

## **Сравнение моделей**

Пусть число пользователей U = 1000.

Реляционная модель:
* Чистый объём: $5636 * 1000 + 72860 = 5.7 ГБ$
* Фактический объём: $6571 * 1000 + 82916 = 6.7 ГБ$
* Избыточность: $1.17$

Нереляционная модель:
* Чистый объём: $10744 * 1000 = 10.7 ГБ$
* Фактический объём: $11212 * 1000 = 11.2 ГБ$
* Избыточность: $1.04$


**Сравнение показало, что NoSQL модель занимает примерно в 2 раза больше памяти, нежели SQL модель, это происходит из-за дублирования данных. Но при этом избыточность меньше. При запросах в реляционной моделе использовалось большее число операций и задействованных таблиц, что усложняет работу с данной моделью. Исходя из всего этого, можно сделать вывод, что для удобства работы лучше выбрать NoSQL модель.**

---