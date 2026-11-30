# 🐾 PATITAS CON HOGAR
### Simulador educativo de ecuaciones diferenciales ordinarias

**Materia:** COM 254 – Métodos Numéricos  
**Desafío:** Ecuaciones Diferenciales  
**Autor:** Carlos Illed Burgoa Orellana

---

## 1. Descripción del proyecto

Patitas con Hogar es una aplicación web educativa que permite simular la evolución de la población de animales dentro de un refugio comunitario mediante una ecuación diferencial ordinaria (EDO) de primer orden.

El proyecto representa una situación hipotética en la que un refugio recibe animales rescatados semanalmente y, al mismo tiempo, realiza adopciones.

El objetivo es analizar cómo evoluciona la población, estimar cuándo se alcanza una meta de reducción y comparar diferentes métodos numéricos con una solución analítica exacta.

## 2. Problema planteado

Un refugio comunitario recibe animales rescatados cada semana, pero las adopciones no siempre ocurren al mismo ritmo.

Cuando la cantidad de animales supera la capacidad del refugio, aumentan los costos de mantenimiento, el hacinamiento y los riesgos sanitarios.

Se plantea la siguiente pregunta:

**¿Cuánto tiempo tarda la población del refugio en alcanzar una meta determinada y qué tan precisos son los métodos de Heun y Runge-Kutta 4 frente a la solución analítica?**

Los datos utilizados son hipotéticos y tienen fines educativos.

## 3. Modelo matemático

Se utiliza una ecuación diferencial ordinaria lineal de primer orden:

\[
\frac{dP}{dt}=R-aP(t)
\]

Con la condición inicial:

\[
P(0)=P_0
\]

### Variables y parámetros

| Símbolo | Descripción | Unidad |
|---|---|---|
| P(t) | Población de animales | Animales |
| t | Tiempo | Semanas |
| R | Ingreso de rescates | Animales/semana |
| a | Coeficiente de adopción | 1/semana |
| P₀ | Población inicial | Animales |

### Supuestos

- El ingreso de rescates es constante.
- Las adopciones son proporcionales a la población existente.
- No se considera capacidad máxima del refugio.
- No se modela la mortalidad por separado.

## 4. Solución analítica

La solución exacta de la ecuación diferencial es:

\[
P(t)=\frac{R}{a}+
\left(P_0-\frac{R}{a}\right)e^{-at}
\]

El punto de equilibrio está definido por:

\[
P^*=\frac{R}{a}
\]

Este valor representa la población hacia la cual tiende el sistema con el paso del tiempo.

## 5. Métodos numéricos implementados

### Método de Heun (RK2)

Es un método de Runge-Kutta de segundo orden que utiliza una predicción inicial y una corrección para aproximar la solución.

### Método Runge-Kutta de cuarto orden (RK4)

Utiliza cuatro evaluaciones de la función derivada por iteración para obtener una aproximación de mayor precisión.

### Comparación analítica

Los resultados numéricos se comparan con la solución analítica para calcular:

- Error absoluto.
- Error relativo porcentual.
- Error absoluto máximo.
- Error relativo máximo.

## 6. Funcionalidades del simulador

- Configuración de la población inicial.
- Modificación del ingreso semanal de rescates.
- Ajuste del coeficiente de adopción.
- Configuración del tiempo de simulación.
- Selección de dos tamaños de paso.
- Definición de una meta de población.
- Simulación mediante Heun y RK4.
- Visualización de gráficas comparativas.
- Tabla de resultados por iteraciones.
- Comparación de precisión entre métodos.
- Cálculo del tiempo estimado para alcanzar la meta.
- Exportación de resultados en formato CSV.
- Restablecimiento de los valores iniciales.
- Validación de parámetros ingresados.

## 7. Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| HTML5 | Estructura de la aplicación |
| CSS3 | Diseño y presentación visual |
| JavaScript | Cálculos matemáticos y simulación |
| Canvas API | Representación de gráficas |
| CSV | Exportación de resultados |

## 8. Estructura del proyecto

```text
DESAFIO-ECUACIONES-DIFERENCIALES/
│
├── index.html
│   ├── Estructura HTML
│   ├── Estilos CSS
│   └── Funciones JavaScript
│
└── README.md
    └── Documentación del proyecto
```

La aplicación integra HTML, CSS y JavaScript dentro del archivo principal `index.html`.

## 9. Instrucciones de ejecución

### Requisitos

- Windows, Linux o macOS.
- Navegador web actualizado.
- No requiere instalación de servidores ni bases de datos.

### Ejecución local

1. Descargar el repositorio desde GitHub.
2. Extraer los archivos.
3. Abrir la carpeta del proyecto.
4. Localizar el archivo `index.html`.
5. Abrirlo con Google Chrome, Microsoft Edge, Mozilla Firefox u Opera.
6. Configurar los parámetros y presionar el botón **Simular**.

También se puede ejecutar mediante Visual Studio Code utilizando la extensión Live Server.

## 10. Parámetros iniciales

El simulador utiliza los siguientes valores predeterminados:

| Parámetro | Valor |
|---|---:|
| Población inicial (P₀) | 40 |
| Ingreso de rescates (R) | 8 |
| Coeficiente de adopción (a) | 0.30 |
| Tiempo de simulación | 12 semanas |
| Paso h | 1 semana |
| Segundo paso h₂ | 0.5 semanas |
| Meta de población | 30 animales |

Estos valores son hipotéticos y pueden modificarse desde la interfaz.

## 11. Limitaciones del modelo

- No considera una capacidad máxima del refugio.
- No incorpora mortalidad de animales.
- Considera constante el ingreso de rescates.
- No contempla variaciones estacionales.
- No representa campañas de adopción extraordinarias.

Por lo tanto, los resultados son una herramienta educativa de análisis y planificación, no predicciones verificadas de un refugio real.

## 12. Conclusión

El proyecto demuestra la aplicación de ecuaciones diferenciales ordinarias en una problemática comunitaria.

Mediante los métodos de Heun y Runge-Kutta de cuarto orden se pueden obtener aproximaciones numéricas y compararlas con la solución analítica.

La herramienta permite comprender la evolución de un sistema dinámico, analizar errores numéricos y relacionar los métodos matemáticos con una situación de la vida real.

---

## 13. Repositorio

**GitHub:**

https://github.com/burgoa2023/DESAFIO-ECUACIONES-DIFERENCIALES

**Autor:** Carlos Illed Burgoa Orellana

**Materia:** COM 254 – Métodos Numéricos
