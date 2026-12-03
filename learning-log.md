# Дневник обучения 

## Занятие 1 — подготовка 17.11.2026

Что сделал:
- Проверил подключение HTML, CSS и JavaScript.
- Настроил Git и SSH.
- Отправил два коммита на GitHub.

Что понял:
- git add ... Выбирает файл для того чтобы именно к нему добавить коммит
- git commit ... Непосредственное добавляет коммит и фиксирует изменения
- git push ... Отправляет изменения в файле и коммите

Что пока непонятно:
- ...

Следующий шаг:
- Повторить семантические теги HTML.

## Занятие 2 - Инструменты и HTML 19.11.2026

Что сделал:

- Проверил и закрепил подготовительный этап, что все программы работают и все подключено
- Повторил правила рабтыт с Git: git status, git add, git commit. git push
- Повторил HTML разметку. Создал Архитектуру страиницы. Семантическую разметку; поработал с заголовками и абзацами: вспомнил как работают ссылки и добавил на свой GitHub ссылку на страничке; вставил изображение и освежил в памяти про формы
- Првоерил работоспособность страницы

Что не понял: 

- Не докнца понятно как работоает форма, надо освежить в документации

Следующий шаг:

- CSS и адаптивность

## Занятие  3 - CSS и адаптивность 20.11.2026

Что сделал: 
- Немного поработал со стилями вспомнил создание классов и как сдлеать страницу адаптивной с помощью относительных едениц rem или %
- flexbox и grid

Что понял:

- Как работают в целом, то есть написания правил
- Каскадность и приоритетность
- Как делать адапативную страницу в общих чертах


Что не понял: 

- Ещё много нюансов осталось понять с flexbox и grid 

Следующий шаг:

Законченная страница и Git

## Занятие 4 Законченная страница и Git 21.11.2026

Что сделал: 
- Сделал ответвлениена в репозитории improve-layout
- Вспомнил как писать правила css 
- Вылажил свой сайт на GitHub

Что понял: 
- Как работает ответвление и как сделать слияние "merge" и "switch"
- Что слишком много пишу кода, надо бы решать задачи с минимум строк

Что не понял: 
- Как писать код компактно и продумать не подглядывая в справочник стили

Следующий шаг:

Основа JavaScript. Значения и условия


## Занятие 5. Основы JavaScript 24.11.2026

Что сделал:

Начал проходить на сайте https://learn.javascript.ru/ самостоятельное обучение по js.


- LEARN.JAVASCRIPT.RU



1. Привет, мир!

- alert("Привет, Мир!");
- команда （console.log();） + в терминале node .(путь) выводит в консоль результат


2. Структура кода

- Речь шла  о том, как делать комментарии на одну (//) или несколько (/**/) строк



3. Строгий режим — "use strict"

- "use strict" должен находится вверху кода, чтобы не допускать неточностей


4. Переменные

let admin;
let nameAdmin;

nameAdmin = "Джон";
admin = nameAdmin;

console.log(admin);


5. Типы данных

let name = "Ilya";

```console.log(`hello  ${1}`); ```// hello 1
```console.log(`hello ${"name"}`);``` // hello name
```console.log(`hello ${name}`);``` // hello Ilya


6.  Взаимодействие: alert, prompt, confirm


let userName = prompt("Как тебя зовут?", "Даня");

```alert(`Привет ${userName}`);```


7. Преобразование типов

Преобразование примитивных типов данных:

- String(); // строка
- Number(); // число
- Boolean(); // булевое ззначение


Что понял: 

- Понял всё в принципе, ранее уже проходил обучение тут

Что не понял: 

- Таких моментов нет


Следующий шаг:

- Базовые операторы, математика


## Занятие 6. Основы JavaScript 25.11.2026

8. Базовые операторы, математика

let a = 1;
let b = 1;
let c = ++a; //2
let d = b++; // 1

console.log(c);
console.log(d);*/


"" + 1 + 0 // "10"
"" - 1 + 0 // -1
true + false // 1
6 / "3" // 2
"2" * "3" // 6
4 + 5 + "px" // "9px"
"$" + 4 + 5 // "$45"
"4" - 2 // 2
"4px" - 2 // NaN
"  -9  " + 5 // " -9 5"
"  -9  " - 5 // -14
null + 1 // 1
undefined + 1 // NaN
" \t \n" - 2*/ // -2


let a = +prompt("Первое число?", 1);
let b = +prompt("Второе число?", 2);

alert(a + b);


9. Операторы сравнения

5 > 4 // true
"ананас" > "яблоко" // false
"2" > "12" // true
undefined == null // true
undefined === null // false 
null == "\n0\n" // false 
null === +"\n0\n" // false 




10. Условное ветвление: if, '?'




if ("0") { 
    console.log("Привет"); // true
}





let nameJS = prompt("Какое официальное название JavaScript?", "");

if (nameJS == "ECMAScript") {
    console.log("Верно!")
} else{
    console.log('Не знаете? "ECMAScript!" ' );
}






let num = prompt("Напишите число", "");

if (num > 0) {
    alert(1)
} else if (num < 0) {
    alert(-1)
} else {
    alert(0) 
}





let result = (a + b < 4) ? "Мало": "Много"




let login;
let message = (login == "Сотрудник") ? "Привет" :
(login == "Директор") ? "Здравствуйте" :
(login == " ") ? "Нет логина" :
"";


Что понял: 

- Почти всё

Что не понял: 

- Были моменты когда не понял как сравнивать null и undefined, но позже разобрался. И был момент, когда думал что две строки в которых числа преобразуются в числа, а они сравниваются как строки

Следующий шаг:

- Логические операторы


## Занятие 7. Основы JavaScript 26.11.2026

11. Логические операторы




alert(null || 2 || undefined); // 2




alert( alert(1) || 2 || alert(3)); // 1, 2




alert(1 && null && 2); // null




alert( alert(1) && alert(2)); // 1, undefined 





alert( null || 2 && 3 || 4); // 3




let value = NaN;

value &&= 10; // NaN
value ||= 20; // 20
value &&= 30; // 30
value ||= 40; // 30

console.log(value);



let age = 91;

if (age >= 14 && age <= 90) {
    console.log("Верно!")
} else {
    console.log("Неверно!")
}





let age = 1000;

if (age < 14 || age > 90) {
    console.log("Верно!")
} else {
    console.log("Неверно!")
}


let age = 91;

if (!(age >= 14) || !(age <= 90) ) {
    console.log("Верно!")
} else {
    console.log("Неверно!")
}





if (-1 || 0) alert( 'first' ); // first
if (-1 && 0) alert( 'second' ); 
if (null || -1 && 1) alert( 'third' ); // third 





let login = prompt("Кто там?", "");
let pass;

if (login === "Админ") {
    pass = prompt("Пароль", "");
    if (pass === "Я Главный") {
        console.log("Здравствуйте!")
    } else if (pass === "" || pass === null ) {
        console.log("Отменено")
    } else {
        console.log("Неверный пароль")
    }
} else if (login === null || login === "" ) {
    console.log("Отменено")
} else {
    console.log("Я вас не знаю")
}


Что сделал:

- Научился писать маленькое ветвление 

Что понял: 

- логическое И(&&) и ИЛИ(||)

Что не понял:

- Не до конца пока хорошо чувствуется (||= &&= ?)

## Занятие 8. Основы JavaScript 27.11.2026

12. Операторы нулевого слияния и присваивания: '??', '??='


alert(undefined ?? NaN ?? null ?? "" ?? " "); // NaN



let city = null;

city ??= "Берлин";
city ??= null;
city ??= "Кёльн";
city ??= "Гамбург";

console.log(city); // "Берлин"




let num1 = 10,
    num2 = 20,
    result;

if (result === null || result === undefined) {
    if (num1 !== null && num1 !== undefined) {
    result = num1;
    } else {
    result = num2;

}
}

let num1 = 10;
let num2 = 20;
let result;

result ??= num1 ?? num2; 


## Занятие 9. Основы JavaScript 30.11.2026

13. Циклы while и for


let i = 3;

while(i) {
    console.log(i--); 
} // 3, 2, 1






let i = 0;

while(++i < 5) {
    console.log(i);
} // 1, 2 , 3, 4

let i = 0;

while(i++ < 5) {
    console.log(i);
} // 1, 2, 3, 4, 5






for(let i = 0; i < 5; i++) {
    console.log(i);
} // 0, 1, 2, 3, 4


for(let i = 0; i < 5; ++i) {
    console.log(i);
} // 0, 1, 2, 3, 4






let i = 0;

while(i < 3) {
    ```console.log( `number ${i}`);
    i++;
} // 0, 1, 2







let num;

do {
    num = prompt("Введите число больше 100", "");
} while(num <= 100 && num);

Не понял:

- Немного плох в логике, последнее задание оказалось сложным для меня

Следующий шаг:

- Повторить задачки, закончтить тему и Конструкция "switch"




## Занятие 10. Основы JavaScript 01.12.2026

let n = 10;


outer: 
for (let i = 2; i <= n; i++) {

    for (let j = 2; j < i; j++) {
        if (i % j === 0) continue outer;
    }  
    console.log(i);
} // 2, 3, 5, 7



## Занятие 11. Основы Java Script 03.12.2026

14. Конструкция "switch"

let browser;

if (browser === "Edge") {
    console.log("You've got the Edge!");
} else if (browser === "Chrome" || browser === "Firefox" || 
    browser === "Safari" || browser === "Opera") {
        console.log("Okay we support these browsers too");
    } else {
        console.log("We hope that this page looks ok!");
    }





const number = +prompt("Введите число между 0 и 3", "");

switch(number) {
    case 0:
        console.log("Вы ввели число 0");
        break;

    case 1:
        console.log("Вы ввесли число 1");
        break

    case 2:
    case 3:
        console.log("Вы ввели число 2, а может и 3");
        break;
}
