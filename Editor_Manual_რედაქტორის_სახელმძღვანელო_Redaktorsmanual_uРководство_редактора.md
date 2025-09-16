[Editor Manual](https://github.com/aibolem/three.js/wiki/Editor_Manual_რედაქტორის_სახელმძღვანელო_Redaktorsmanual_Руководство_редактора)

linked: https://github.com/mrdoob/three.js/wiki/Editor-Manual


```
first I put maschine manual language, to find easy! 

next are "högbærgs [hagel](https://sv.wikipedia.org/wiki/Hagel) schtudierungs 🅱institutet SETKWA 뗴ㅉㅎ სეტჸვა ძhohიунДЗЭЙ ტიuლიბაში" ტოლიბაში=თამადა ㄹᵉ🌷ㅊ тЮЛიвАшㅎ ㅌ² განმარტება შემდგომში. 

ÅNgSTRÖMm'ㄷsㅌVERIge (SVERIgE's "ㄷSFERIgE" svenska) ÅიRöRA BørjÅLJUS  eller Aurora Borjomis (bonjovus) , det samma Aurora BÅrgaljus ... BÅgljus = 

ВогЛюсь, дуговой свет 🌈 

ჼвРАДугი норс Physic Chemie ЛомоноСов МенДеЛёв (g'LoMohocoB or LOMONOSOV MENDELEEV) Pycckuü Русский ... ₽_RussiÅH

 

해² ношДвÅილ

```


How to implement scripts Scripts enable the implementation of dynamic logic in editor-based applications. For each 3D object in the scene graph, it is possible to add one or more scripts. Lifecycle methods Each script can implement the following lifecycle methods: update(): Executed right before a frame is going to be rendered. Its primary purpose is to update the state of the 3D object which owns the script. The method has an event parameter which holds a time and delta property. time represents the elapsed time in milliseconds and delta represents the time between two frames in milliseconds. init(): Executed once after the application has been loaded. start(): Executed once when the application is ready to start rendering. stop(): Executed once when the application is stopped. Events It is also possible to implement event listeners for selected browser events. The following events are supported by the editor: keydown keyup pointerdown pointerup pointermove Script variables Certain application components are accessible in the scope of scripts as variables: player: A reference to the application player (a wrapper component which executes the editor application). renderer: A reference to the renderer. scene: A reference to the scene graph. camera: A reference to the application's camera. Miscellaneous Code outside of lifecycle and event listeners is immediately executed when the script is loaded. The this reference can be used to refer to the 3D object which owns the script.

რედაქტორის სახელმძღვანელო

როგორ განვახორციელოთ სკრიპტები
სკრიპტები რედაქტორზე დაფუძნებულ აპლიკაციებში დინამიური ლოგიკის დანერგვის საშუალებას იძლევა. სცენის გრაფიკში თითოეული 3D ობიექტისთვის შესაძლებელია ერთი ან მეტი სკრიპტის დამატება.

სასიცოცხლო ციკლის მეთოდები
თითოეულ სკრიპტს შეუძლია შემდეგი სასიცოცხლო ციკლის მეთოდების განხორციელება:

update(): სრულდება ფრეიმის რენდერირებამდე. მისი ძირითადი მიზანია სკრიპტის მფლობელი 3D ობიექტის მდგომარეობის განახლება. მეთოდს აქვს eventპარამეტრი, რომელიც შეიცავს timeდა deltaთვისებას. timeწარმოადგენს გასულ დროს მილიწამებში და deltaწარმოადგენს ორ ფრეიმს შორის დროს მილიწამებში.
init(): შესრულდება ერთხელ აპლიკაციის ჩატვირთვის შემდეგ.
start(): სრულდება ერთხელ, როდესაც აპლიკაცია მზადაა რენდერინგის დასაწყებად.
stop(): სრულდება ერთხელ, როდესაც აპლიკაცია შეჩერებულია.
ღონისძიებები
ასევე შესაძლებელია ბრაუზერის არჩეული მოვლენებისთვის მოვლენების მსმენელების დანერგვა. რედაქტორი მხარს უჭერს შემდეგ მოვლენებს:

keydown
keyup
pointerdown
pointerup
pointermove
სკრიპტის ცვლადები
გარკვეული აპლიკაციის კომპონენტები სკრიპტების ფარგლებში ხელმისაწვდომია ცვლადების სახით:

player: მითითება აპლიკაციის პლეერზე (შემაფუებელი კომპონენტი, რომელიც ასრულებს რედაქტორის აპლიკაციას).
renderer: რენდერერზე მითითება.
scene: სცენის გრაფიკზე მითითება.
camera: აპლიკაციის კამერაზე მითითება.
სხვადასხვა
სასიცოცხლო ციკლისა და მოვლენების მსმენელების გარეთ არსებული კოდი დაუყოვნებლივ სრულდება სკრიპტის ჩატვირთვისას.
მითითების thisგამოყენება შესაძლებელია სკრიპტის მფლობელი 3D ობიექტის მითითებისთვის.


Redaktörsmanual  

Hur man implementerar skript Skript möjliggör implementering av dynamisk logik i editorbaserade applikationer. För varje 3D-objekt i scengrafen är det möjligt att lägga till ett eller flera skript. Livscykelmetoder Varje skript kan implementera följande livscykelmetoder: update(): Exekveras precis innan en bildruta ska renderas. Dess primära syfte är att uppdatera tillståndet för det 3D-objekt som äger skriptet. Metoden har en eventparameter som innehåller en timeand- deltaegenskap. timerepresenterar den förflutna tiden i millisekunder och deltarepresenterar tiden mellan två bildrutor i millisekunder. init()Körs en gång efter att applikationen har laddats. start()Körs en gång när applikationen är redo att börja rendera. stop()Körs en gång när applikationen stoppas. Händelser Det är också möjligt att implementera händelselyssnare för utvalda webbläsarhändelser. Följande händelser stöds av redigeraren: keydown keyup pointerdown pointerup pointermove Skriptvariabler Vissa applikationskomponenter är tillgängliga inom skriptens omfattning som variabler: playerEn referens till applikationsspelaren (en wrapper-komponent som kör redigeringsprogrammet). rendererEn referens till renderaren. sceneEn referens till scengrafen. cameraEn referens till applikationens kamera. Diverse Kod utanför livscykel- och händelselyssnare körs omedelbart när skriptet laddas. Referensen thiskan användas för att referera till det 3D-objekt som äger skriptet.

Руководство редактора

https://aibolem.github.io/three.js/manual/ru/tips.html

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d05093cb-6f75-4dce-a6f0-ca389d4828a1" />


Как реализовать скрипты 

Скрипты позволяют реализовать динамическую логику в приложениях, работающих на основе редактора. Для каждого 3D-объекта в графе сцены можно добавить один или несколько скриптов. Методы жизненного цикла Каждый скрипт может реализовывать следующие методы жизненного цикла: update(): выполняется непосредственно перед рендерингом кадра. Его основная цель — обновить состояние 3D-объекта, которому принадлежит скрипт. Метод имеет eventпараметр, содержащий свойство timeи delta. timeпредставляет прошедшее время в миллисекундах, а deltaпредставляет время между двумя кадрами в миллисекундах. init(): Выполняется один раз после загрузки приложения. start(): Выполняется один раз, когда приложение готово начать рендеринг. stop(): Выполняется один раз при остановке приложения. События Также можно реализовать прослушиватели событий для выбранных событий браузера. Редактор поддерживает следующие события: keydown keyup pointerdown pointerup pointermove Переменные скрипта Некоторые компоненты приложения доступны в скриптах как переменные: player: Ссылка на проигрыватель приложения (компонент-оболочка, который выполняет приложение-редактор). renderer: Ссылка на рендерер. scene: Ссылка на граф сцены. camera: Ссылка на камеру приложения. Разнообразный Код вне жизненного цикла и прослушивателей событий выполняется немедленно при загрузке скрипта. Ссылку thisможно использовать для ссылки на 3D-объект, которому принадлежит скрипт.



https://aibolem.github.io/three.js/editor/index.html

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/1c3e980b-5810-4d55-b204-4627ac869014" />

https://aibolem.github.io/three.js/manual/examples/examples/index.html

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/87e82b23-8c07-4585-8192-0fce11f0d6ea" />


https://aibolem.github.io/three.js/manual/examples/tips-preservedrawingbuffer.html

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/fcb66215-ee04-4b6d-afda-9310b4a7689b" />

https://aibolem.github.io/three.js/manual/examples/3dlut-base-cube-maker.html

<img width="1024" height="32" alt="identity-lut-s32" src="https://github.com/user-attachments/assets/33a1b299-2307-4e12-9416-aaecdaaed202" />

https://aibolem.github.io/three.js/manual/examples/cameras-z-fighting.html

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/972ebf78-0d36-43ad-bae1-31b19b34600a" />

