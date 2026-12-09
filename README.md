[![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/)

# Proyecto final · Modelado matemático de la interacción entre bacterias y bacteriófagos

[Informe en PDF](Proyecto%20final.pdf) · [Cuaderno de MATLAB](Anaya_M26210090.mlx) · [Datos originales](Data2.csv)

Proyecto académico de la asignatura **Modelado Matemático**. A partir de tres series temporales se identificó un sistema de ecuaciones diferenciales mediante regresión simbólica en Eureqa. En MATLAB se ajustaron los parámetros, se estudiaron los equilibrios y se compararon las trayectorias numéricas con las observaciones.

**Alumno:** Marco Anaya Echavarria · M26210090  
**Docente:** Dr. Paul Antonio Valle Trujillo  
**Departamento:** Ingeniería Eléctrica y Electrónica  
**Institución:** Tecnológico Nacional de México / Instituto Tecnológico de Tijuana  
**Programa:** Maestría en Ciencias de la Ingeniería

---

## Contenido

1. [Resumen y objetivos](#objetivos)
2. [Datos y procesamiento](#datos)
3. [Modelo matemático](#modelo)
4. [Ajuste y resultados](#ajuste)
5. [Equilibrios y estabilidad](#equilibrios)
6. [Simulaciones numéricas](#simulaciones)
7. [Archivos y ejecución en MATLAB](#ejecucion)
8. [Conclusiones y referencias](#referencias)

<a id="objetivos"></a>
## 1. Resumen y objetivos

El proyecto estudia qué tendencias de las tres series puede explicar un mismo sistema autónomo. Se propone la interacción bacteria–bacteriófago como **hipótesis de interpretación**. La procedencia biológica de las series queda por confirmar.

Los objetivos específicos son

- Comparar los datos originales con sus versiones suavizadas y normalizadas.
- Seleccionar una estructura matemática para cada derivada y estimar sus coeficientes.
- Determinar los equilibrios admisibles y estudiar su estabilidad local.
- Contrastar las predicciones del modelo con las gráficas y reconocer sus limitaciones.

[Volver al contenido](#contenido)

<a id="datos"></a>
## 2. Datos y procesamiento

El archivo [Data2.csv](Data2.csv) contiene 14 observaciones desde $t=0$ hasta $t=26$, separadas por dos unidades de tiempo. La unidad física del tiempo no está especificada.

| Serie | Interpretación propuesta |
|---|---|
| $x(t)$ | Abundancia relativa de bacterias resistentes |
| $y(t)$ | Abundancia relativa de bacterias susceptibles |
| $z(t)$ | Abundancia relativa de bacteriófagos libres |

La función **getdata** permite aplicar un filtro gaussiano de cinco muestras y dividir cada serie por su máximo. Cuando se activan ambas opciones, primero se suaviza y después se normaliza. El tiempo conserva su escala original.

[Datos originales](Simulaciones/data_raw.pdf) · [Datos procesados](data_smooth_normalize.csv) · [Gráfica de datos procesados](Simulaciones/data_smooth_normalize.pdf)

<a id="modelo"></a>
## 3. Modelo matemático

La estructura seleccionada para el ajuste es

$$
\begin{aligned}
\dot{x}&=p_1x-p_2zx^3,\\
\dot{y}&=p_3y-p_4yz,\\
\dot{z}&=p_5yz+xy^2z^2.
\end{aligned}
$$

| Parámetro | Valor ajustado | Función |
|---|---:|---|
| $p_1$ | 0.12581 | Crecimiento lineal de $x$ |
| $p_2$ | 0.11770 | Atenuación cúbica de $x$ dependiente de $z$ |
| $p_3$ | 0.033533 | Crecimiento lineal de $y$ |
| $p_4$ | 0.38304 | Disminución de $y$ por interacción con $z$ |
| $p_5$ | 0.16632 | Aumento de $z$ asociado al producto $yz$ |

El coeficiente de $xy^2z^2$ permanece fijo en uno. Como las variables procesadas son adimensionales, todos los coeficientes tienen unidades de tiempo inverso.

<a id="ajuste"></a>
## 4. Ajuste y resultados

La función **fitmodel** integra el sistema mediante Heun y utiliza **fitnlm** para estimar cinco parámetros por mínimos cuadrados no lineales. El estado inicial procesado es aproximadamente

$$
(x_0,y_0,z_0)=(0.12987,1,0.08158).
$$

El cuaderno reporta una suma de cuadrados residual de **0.040** para el ajuste normalizado. Las 42 respuestas corresponden a tres variables en 14 tiempos.

- [Ajuste con datos suavizados y normalizados](Simulaciones/data_norm_fit_smooth_normalize.pdf)

**Resultado principal.** La serie $z$ alcanza 1 en $t=16$ y desciende a 0.93158 en $t=20$. Para estados y parámetros no negativos, ambos términos de $\dot z$ son no negativos. Por ello, el sistema puede aproximar una meseta, pero no reproducir ese descenso. El error global debe interpretarse junto con las curvas individuales.

<a id="equilibrios"></a>
## 5. Equilibrios y estabilidad

Para los parámetros ajustados, $\dot z=yz(p_5+xyz)$ obliga a que $y=0$ o $z=0$ en cualquier equilibrio no negativo. Si $z=0$, las otras dos ecuaciones obligan a que $x=y=0$. Si $y=0$, queda $x(p_1-p_2zx^2)=0$.

Se obtienen dos familias admisibles, donde $s$ representa el valor de $z$ en equilibrio.

$$
E_0(s)=(0,0,s),\quad s\geq0,
\qquad
E_+(s)=\left(\sqrt{\frac{p_1}{p_2s}},0,s\right),\quad s>0.
$$

El origen pertenece a la primera familia. El punto con $z=1$ y $x=\sqrt{p_1/p_2}$ es un representante de la segunda. Las soluciones con coordenadas negativas quedan fuera de la interpretación biológica.

La matriz jacobiana es

$$
J=
\begin{pmatrix}
p_1-3p_2zx^2&0&-p_2x^3\\
0&p_3-p_4z&-p_4y\\
y^2z^2&p_5z+2xyz^2&p_5y+2xy^2z
\end{pmatrix}.
$$

| Familia | Valores propios | Interpretación local |
|---|---|---|
| $E_0(s)$ | $p_1,\ p_3-p_4s,\ 0$ | Inestable porque $p_1>0$ |
| $E_+(s)$ | $-2p_1,\ p_3-p_4s,\ 0$ | Inestable si $s<p_3/p_4$. Si $s>p_3/p_4$, las dos direcciones transversales son atractivas |

El umbral es $p_3/p_4\approx0.08754$. En la igualdad aparecen dos valores propios nulos y se requiere análisis adicional. Ningún punto individual de una familia continua puede atraer a todos los estados cercanos, ya que existen otros equilibrios arbitrariamente próximos.

[Gráfica de equilibrios](Simulaciones/Equilibria.pdf)

<a id="simulaciones"></a>
## 6. Simulaciones numéricas

El cuaderno incluye Euler y Heun. Euler avanza con la pendiente inicial del paso. Heun calcula una predicción y corrige el avance con el promedio de las pendientes inicial y predicha.

Con los parámetros positivos del ajuste y estados estrictamente positivos, la tercera variable aumenta. Esta propiedad excluye las órbitas periódicas en el interior del dominio positivo.
<a id="ejecucion"></a>
## 7. Archivos y ejecución en MATLAB

| Archivo | Contenido |
|---|---|
| [Anaya_M26210090.mlx](Anaya_M26210090.mlx) | Cuaderno principal con código, resultados y funciones auxiliares |
| [Proyecto final.pdf](Proyecto%20final.pdf) | Informe del proyecto |
| [Data2.csv](Data2.csv) | Datos de entrada |
| [data_smooth_normalize.csv](data_smooth_normalize.csv) | Series procesadas |
| [Simulaciones](Simulaciones/) | Cuatro gráficas en PDF |

### Requisitos

- MATLAB con Live Editor.
- Statistics and Machine Learning Toolbox para **fitnlm**.
- Symbolic Math Toolbox para el cálculo simbólico de equilibrios.

### Procedimiento

1. Descarga el repositorio y descomprime sus archivos. Conserva los nombres y las rutas relativas.
2. Abre en MATLAB la carpeta que contiene **Data2.csv** y **Anaya_M26210090.mlx**. Si utilizas MATLAB Online, carga primero los archivos.
3. Ejecuta las secciones del cuaderno en orden, desde la lectura de datos hasta las simulaciones.
4. Compara los parámetros y las gráficas con el informe y las gráficas de Simulaciones. Para reproducir el ajuste de la sección 4, activa tanto el suavizado como la normalización.
5. Si cambias el paso de integración, comprueba que los tiempos simulados coincidan con los tiempos de observación antes de comparar resultados.

Para abrir el cuaderno desde la ventana de comandos, ejecuta

~~~matlab
assert(isfile('Data2.csv'), 'Selecciona la carpeta del proyecto');
open('Anaya_M26210090.mlx')
~~~

<a id="referencias"></a>
## 8. Conclusiones y referencias

El modelo describe el aumento de $x$, la disminución predominante de $y$ y la acumulación de $z$. La pérdida bilineal de $y$ admite una interpretación por encuentros. Los términos de mayor grado se interpretan como relaciones empíricas. La comparación se realizó sobre las series utilizadas para estimar los parámetros, por lo que queda pendiente evaluar la predicción con datos independientes.

1. Bohannan, B. J. M., y Lenski, R. E. (2000). [Linking genetic change to community evolution](https://doi.org/10.1046/j.1461-0248.2000.00161.x). *Ecology Letters*, 3, 362–377.
2. Burmeister, A. R., y Turner, P. E. (2020). [Trading-off and trading-up in the world of bacteria-phage evolution](https://doi.org/10.1016/j.cub.2020.07.036). *Current Biology*, 30, R1120–R1124.

[Volver al contenido](#contenido)

