# dam-android

**Español** | [English](#english)

Aplicaciones Android en Kotlin hechas en el ciclo de DAM, en orden cronológico: listas, bases de datos locales con Room, consumo de APIs REST, exámenes y un proyecto de fin de módulo.

| Carpeta | Qué es | Periodo |
|---|---|---|
| [`Jesuitas`](Jesuitas/) | App Android sencilla que hice durante el ciclo de DAM y subí en octubre de 2022. Es una pantalla con la información de contacto de un colegio de Logroño (nombre, dirección, teléfono y correo) y un botón de "me gusta" que muestra un mensaje en pantalla. | 2022-10 |
| [`Android_Examen1`](Android_Examen1/) | Examen de Android del ciclo de DAM (25 de noviembre de 2022). Es una app en Kotlin para hacer un pedido en una cafetería: se introduce el correo, el número de cafés y el tipo de servicio (consumo en barra, para llevar con un recargo de 0,10 €, o en terraza con 0,50 €), y se puede añadir helado por 0,25 €. | 2022-11 |
| [`Android_Entrega6`](Android_Entrega6/) | Entrega de Android del ciclo de DAM (diciembre de 2022). Es una app en Kotlin con una lista de películas: una pantalla de bienvenida, la lista y una pantalla de detalle de cada película, navegando entre ellas con fragmentos y el componente de navegación de Jetpack. | 2022-12 |
| [`RecuperacionAndroidfull`](RecuperacionAndroidfull/) | Aplicación Android en Kotlin con una agenda de contactos: una lista (`ListFragment`, `RecyclerView` con `ContactoAdapter`) y una pantalla de detalle (`DetailFragment`) con navegación entre fragmentos mediante Navigation y Safe Args. Los datos de los cinco contactos (ficticios) están en `strings.xml` y se cargan desde `Datasource`. El menú abre una página web con un `Intent`. | 2022-12 |
| [`Android_Entrega11`](Android_Entrega11/) | App Android en Kotlin (marzo-mayo de 2023, ciclo de DAM) que busca películas en la API de IMDb (`imdb-api.com`) y muestra los resultados. | 2023-03 / 2023-05 |
| [`MarcadorExamenRec22023`](MarcadorExamenRec22023/) | Examen de recuperación de Android del ciclo de DAM (abril de 2023). Es una app en Kotlin con un marcador de baloncesto: tres botones (triple, doble y tiro libre) que suman puntos al marcador a través de un ViewModel con DataBinding. El proyecto también incluye una base de datos local con Room con una tabla de alumnos (nombre, apellido, DNI, año de nacimiento y si es repetidor) y su DAO. | 2023-04 |
| [`Android_Entrega9`](Android_Entrega9/) | Entrega de Android del ciclo de DAM (abril de 2023). Es una app en Kotlin para guardar canciones en una base de datos local con Room: se añaden con su título, grupo o cantante, álbum y año, y se muestran en una lista. | 2023-04 |
| [`Android_Entrega11_bis`](Android_Entrega11_bis/) | App Android en Kotlin (mayo de 2023, ciclo de DAM) que busca álbumes de música en la API pública de búsqueda de iTunes y muestra su carátula, título y artista. Es una segunda versión de [Android_Entrega11](https://github.com/IkerAbad/Android_Entrega11), que hacía lo mismo con películas. | 2023-05 |
| [`PMDM_Junio_Android`](PMDM_Junio_Android/) | App Android en Kotlin (mayo de 2023, ciclo de DAM, módulo de programación multimedia y dispositivos móviles). El nombre de la aplicación es "Ordinaria 2023" y trata de un catálogo de películas. | 2023-05 |

Cada carpeta conserva su propio README, licencia y `.gitignore`. El historial de commits de cada proyecto original está incluido en este repositorio. La licencia MIT no cubre `RecuperacionAndroidfull`, que es código del profesor.

---

## English

Android apps in Kotlin from my DAM course, in chronological order: lists, local databases with Room, REST API clients, exams and an end-of-module project.

| Folder | What it is | Period |
|---|---|---|
| [`Jesuitas`](Jesuitas/) | A simple Android app I made during my DAM vocational course and uploaded in October 2022. It is a single screen with the contact details of a school in Logroño (name, address, phone and email) and a "like" button that shows a short message. | 2022-10 |
| [`Android_Examen1`](Android_Examen1/) | Android exam from my DAM vocational course (25 November 2022). A Kotlin app for placing an order at a coffee shop: you enter your email, the number of coffees and the type of service (at the counter, takeaway with a 0.10 € surcharge, or on the terrace for 0.50 €), and you can add ice cream for 0.25 €. | 2022-11 |
| [`Android_Entrega6`](Android_Entrega6/) | Android hand-in from my DAM vocational course (December 2022). A Kotlin app with a list of movies: a welcome screen, the list, and a detail screen for each movie, navigating between them with fragments and Jetpack Navigation. | 2022-12 |
| [`RecuperacionAndroidfull`](RecuperacionAndroidfull/) | Kotlin Android app with a contact book: a list screen (`ListFragment`, a `RecyclerView` with `ContactoAdapter`) and a detail screen (`DetailFragment`), connected through Navigation with Safe Args. The five (fictional) contacts live in `strings.xml` and are loaded by `Datasource`. The menu opens a web page through an `Intent`. | 2022-12 |
| [`Android_Entrega11`](Android_Entrega11/) | An Android app in Kotlin (March to May 2023, DAM vocational course) that searches for movies in the IMDb API (`imdb-api.com`) and shows the results. | 2023-03 / 2023-05 |
| [`MarcadorExamenRec22023`](MarcadorExamenRec22023/) | Android resit exam from my DAM vocational course (April 2023). A Kotlin app with a basketball scoreboard: three buttons (three-pointer, two-pointer and free throw) that add points to the score through a ViewModel with DataBinding. The project also includes a local Room database with a students table (first name, surname, ID number, birth year and whether they are repeating) and its DAO. | 2023-04 |
| [`Android_Entrega9`](Android_Entrega9/) | Android hand-in from my DAM vocational course (April 2023). A Kotlin app that stores songs in a local Room database: you add them with a title, band or singer, album and year, and they are shown in a list. | 2023-04 |
| [`Android_Entrega11_bis`](Android_Entrega11_bis/) | An Android app in Kotlin (May 2023, DAM vocational course) that searches for music albums in the public iTunes Search API and shows their cover, title and artist. It is a second version of [Android_Entrega11](https://github.com/IkerAbad/Android_Entrega11), which did the same with movies. | 2023-05 |
| [`PMDM_Junio_Android`](PMDM_Junio_Android/) | An Android app in Kotlin (May 2023, DAM vocational course, mobile development module). The app is named "Ordinaria 2023" and is a movie catalogue. | 2023-05 |

Each folder keeps its own README, license and `.gitignore`. The commit history of every original project is included in this repository. The MIT license does not cover `RecuperacionAndroidfull`, which is my teacher's code.
