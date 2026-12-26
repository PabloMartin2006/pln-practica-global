# Silabación en español: sylly.es frente a silabeador

Práctica global de PLN. Desde R se usa la librería Python
[silabeador](https://github.com/fsanzl/silabeador) mediante `reticulate` y se compara con `sylly.es`.

## Ficheros
- `practica.Rmd`: instalación, pruebas y resultados.
- `datos/palabras_dificiles.csv`: lista de 23 palabras del enunciado.
- `datos/edfu.csv`: corpus [EDFU](https://github.com/linhd-postdata/edfu) (106.361 palabras).

## Resultados (accuracy, %)

| Prueba | sylly.es | silabeador (con excepciones) | silabeador (sin excepciones) |
|---|---|---|---|
| Palabras difíciles | 47,83 | 73,91 | 82,61 |
| EDFU | 75,08 | 99,14 | 99,82 |

- silabeador supera claramente a sylly.es en ambas pruebas.
- Se confirma la cifra documentada en EDFU (99,81 %; aquí 99,82 %) usando `exceptions=False`.
- Con excepciones (opción por defecto), 32 palabras lanzan un `TypeError`; cuentan como fallo.
- En la lista, `subrayar` la acierta sylly.es y la falla silabeador.
- La lista espera `psi-co-lo-gía`, pero la división correcta es `psi-co-lo-gí-a`
  (hiato). Se ha mantenido el enunciado original.
- A sylly.es se le pasa `min.length = 1` (por defecto no divide palabras cortas).

## Ejecución en los EE.RR. UPM (Ubuntu)

    git clone <URL-del-repositorio>
    cd <repositorio>
    Rscript -e 'rmarkdown::render("practica.Rmd")'

O abrir `practica.Rmd` en RStudio y pulsar *Knit*. La primera vez necesita Internet:
el Rmd instala los paquetes de R, el entorno virtual de Python y LaTeX si faltan.
La ejecución tarda unos 4-5 minutos.
