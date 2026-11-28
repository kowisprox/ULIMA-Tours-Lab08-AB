# Laboratorio 08 — Entrega parcial (A y B)

Universidad de Lima — Ingeniería de Software II — 2026-2.
Proyecto Java 17 + Maven, basado en ULIMA Tours.

## Alcance entregado ahora
- **Parte A, caja blanca:** grafo y nueve caminos básicos de `PoliticaCancelacion.porcentajeReembolso`, pruebas `CB01` a `CB09`.
- **Parte B, caja negra:** clases de equivalencia para registrar clientes, casos `CN01` a `CN27` (el último con etiqueta `defecto`).
- **Partes C, D y E:** fuera de esta entrega parcial. No se incluyen implementaciones adicionales para estas partes.

`src/main` proviene íntegramente del proyecto de partida: no se modificó.
El `pom.xml` también se mantiene original, aunque incluye dependencias de otras partes del laboratorio.
El `ENUNCIADO.md` original se conserva para referencia; sus partes C-E **no** están entregadas aquí.

## Ejecutar
1. Instalar JDK 17+ y Maven 3.9+.
2. En la raíz de este proyecto:

```bash
mvn clean test
```

3. Ver reporte JaCoCo en `target/site/jacoco/index.html`, buscar `PoliticaCancelacion`.
4. Para ejecutar solo la prueba etiquetada como defecto (se espera que falle con el código base):

```bash
mvn test -Dexcluir.grupos=ninguno -Dgroups=defecto
```

## Defecto documentado: DEF-01 / CN27
Al registrar el mismo pasaporte con letras en distinta capitalización, el servicio comprueba
la existencia **antes** de convertir el número a mayúsculas. Según R3, debería lanzar
`ValidacionException(numeroDocumento)` sin guardar un registro nuevo.
La prueba CN27 está marcada `@Tag("defecto")` y excluida del ciclo normal, conforme al enunciado.
No se alteró `src/main` para corregir este defecto.

## Nota de verificación
Los reportes Surefire/JaCoCo que venían dentro del ZIP original son evidencia **previa**
(9 pruebas CB y 26 CN aprobadas). No equivale a haber ejecutado Maven nuevamente sobre
este paquete limpio. Antes de entregar, ejecutar `mvn clean test`, hacer captura de la
cobertura de ramas de `PoliticaCancelacion` y sustituir la evidencia previa en el PDF si corresponde.
