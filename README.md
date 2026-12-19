# EcoAves

Prototipo de aplicación móvil para la conservación de las aves de la Laguna de Sonso, en el Valle del Cauca. Este repositorio contiene la versión final.

| | |
|---|---|
| Trabajo de grado | EcoAves: un prototipo de aplicación móvil para la conservación de aves en la Laguna de Sonso |
| Autores | Anderson Calderón Guevara y Joan Manuel Calderón Gutiérrez |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C38-EcoAves](https://github.com/cardel-trabajos-de-grado/C38-EcoAves): primera versión, de enero de 2024<br>[C38-EcoAvesApp](https://github.com/cardel-trabajos-de-grado/C38-EcoAvesApp): versión intermedia, de febrero a abril de 2024<br>[C38-ecoavesapp-master](https://github.com/cardel-trabajos-de-grado/C38-ecoavesapp-master): versión final, de abril a junio de 2024 (este repositorio) |
| Repositorio original | https://github.com/sranderca/ecoavesapp-master |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C38-ecoaves-web/ |

## De qué trata

La Laguna de Sonso es el humedal más grande del Valle del Cauca y el número de especies de aves amenazadas en ella ha aumentado, según el documento del trabajo. Los autores señalan que parte de la población cercana desconoce esa riqueza y el daño que causa la actividad humana.

El objetivo general fue "desarrollar una aplicación móvil para la gestión de información de conservación de aves en la Laguna de Sonso, en el Valle del Cauca". El resultado es una aplicación con una guía de aves, lecciones con cuestionario y un juego. Su estrategia educativa es el aprendizaje basado en casos, que los autores eligieron tras compararlo con el aprendizaje basado en problemas y en proyectos.

## Cómo funciona

El usuario se registra o ingresa con correo y contraseña. Después navega por tres pestañas:

| Pestaña | Contenido |
|---|---|
| Aprender | Lecciones por secciones, cuestionarios y el juego EcoHábitats |
| Home | Información y fotos de la laguna; menú lateral con avatar, puntaje y logros |
| Aves | Lista alfabética con búsqueda por nombre y ficha de cada especie |

La ficha de un ave muestra la descripción, el orden, la familia, la probabilidad de verla, dónde encontrarla y su estado de conservación.

Cada respuesta correcta de un cuestionario suma 10 puntos, y completar uno sin errores otorga el logro de esa lección. Hay seis logros, uno por lección. EcoHábitats es un juego de memoria con seis parejas de ave y hábitat; cada pareja encontrada suma 5 puntos.

Los datos están en Firebase. Firestore guarda las colecciones `Aves`, `Lecciones` (con las subcolecciones `SectionLection` y `Cuestionario`) y `users`, donde quedan el puntaje y los logros. La aplicación indica que las imágenes de las aves provienen de eBird y están sujetas a los términos del Cornell Lab of Ornithology.

## Tecnologías

React Native 0.73.6 con Expo 50, en JavaScript y TypeScript. Firebase aporta la autenticación, la base de datos y el almacenamiento de imágenes. La navegación usa React Navigation y las animaciones, Lottie.

## Estructura del repositorio

```text
App.tsx                  navegación y control de sesión
app/screens/             ingreso, inicio, aves, lecciones y perfil
app/lessoonLection/      lecciones, cuestionarios, puntaje, logros y juego
app/data/                consultas a Firestore y tres aves de ejemplo
assets/                  imágenes, iconos y animación
firebaseConfig.js        conexión con Firebase
eas.json                 perfiles de compilación; "preview" genera un APK
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hacen falta Node.js y un proyecto de Firebase con autenticación por correo y las colecciones cargadas.

Los autores indican estos comandos:

```bash
npm install -g npm
npm install -g expo-cli exp
npm install --global yarn
yarn install
```

Para iniciar el servidor de desarrollo, `package.json` define `yarn start`.

Los autores también publicaron el [APK de la aplicación](https://drive.google.com/file/d/1Xbpo6QHdmd8ox8hwBvYXNwzEsBNqSSJu/view?usp=sharing). La vigencia del enlace está sin confirmar.

## Resultados

El documento del trabajo (mayo de 2024, capítulo 6) reporta una encuesta a 20 personas, entre ellas dos biólogos de la CVC, observadores de aves y residentes de Buga:

| Aspecto | Resultado |
|---|---|
| Familiarizarse con la aplicación | El 90 % tardó diez minutos o menos |
| Seguir usándola | 70 % muy probable y 25 % probable |
| Recomendarla | 75 % muy probable y 20 % probable |
| Aspecto visual | 70 % muy satisfecho y 30 % satisfecho |
| Conocimiento sobre hábitats tras usarla | 17 personas en el nivel 5 y 3 en el nivel 4, de 5 |

El conocimiento es el que cada persona declaró en la encuesta.

## Limitaciones

- El contenido de las colecciones de Firestore no está en el repositorio. Sin él, la guía de aves y las lecciones aparecen vacías.
- La lista de aves usa un componente exclusivo de Android, la plataforma en la que se centró el trabajo.
- El documento da dos cifras de especies de la laguna: 118 en la introducción y 198 en las conclusiones.
- Repetir un cuestionario vuelve a sumar puntos. Si el nuevo intento tiene errores, se pierde el logro.
- No hay pruebas automatizadas.

## Licencia

El repositorio no declara licencia.
