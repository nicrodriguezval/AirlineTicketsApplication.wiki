Esta clase control consiste en dos métodos:

## Método validarReservaVuelta
En el método **validarReservaVuelta** tenemos las siguientes posibilidades:
<table>
  <tr>
    <td>verificarFechaSelected</td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarHoraSelected</td>
    <td> </td>
    <td>F</td>
    <td>V</td>
  </tr>
  <tr>
    <td><strong>Resultado</strong></td>
    <td>F</td>
    <td>F</td>
    <td>V</td>
  </tr>
</table>

Así que, con base en **validarReservaVuelta** tenemos las siguientes **Pruebas Funcionales**:

<table>
  <tr>
    <td><strong>Prueba</strong></td>
    <td><strong>fecha</strong></td>
    <td><strong>hora</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>1- Test FechaExisteVuelta</td>
    <td>19/21/6801</td>
    <td>12:00</td>
    <td>Fecha de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td></td>
    <td>0x/00/asdc</td>
    <td>12:00</td>
    <td>Fecha de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td>2- Test HoraExisteVuelta</td>
    <td>01/12/2019</td>
    <td>as:df</td>
    <td>Hora de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td></td>
    <td>15/01/2020</td>
    <td>25:2d</td>
    <td>Hora de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td>3- Test AllCorrectVuelta</td>
    <td>15/12/2019</td>
    <td>11:00</td>
    <td>Todo Correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>01/1/2020</td>
    <td>14:00</td>
    <td>Todo Correcto</td>
  </tr>
</table>

## Método validarReservaIda

En el método **validarReservaIda** tenemos las siguientes posibilidades:

<table>
  <tr>
    <td>verificarOrigenSelected</td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  <tr>
  <tr>
    <td>verificarDestinoSelected</td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  <tr>
  <tr>
    <td>verificarFechaSelected</td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
  <tr>
  <tr>
    <td>verificarHoraSelected</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
  <tr>
  <tr>
    <td><strong>Resultado</strong></td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>V</td>
  <tr>
</table>

Así que, con base en **validarReservaIda** tenemos las siguientes **Pruebas Funcionales**:

<table>
  <tr>
    <td><strong>Prueba</strong></td>
    <td><strong>origen</strong></td>
    <td><strong>destino</strong></td>
    <td><strong>fecha</strong></td>
    <td><strong>hora</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>4- Test OrigenExiste</td>
    <td>El Cairo</td>
    <td>Ámsterdam</td>
    <td>01/01/2020</td>
    <td>12:00</td>
    <td>Ubicación de origen inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td></td>
    <td>San Petesburgo</td>
    <td>Jerusalén</td>
    <td>01/01/2020</td>
    <td>12:00</td>
    <td>Ubicación de origen inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td>5- Test DestinoExiste</td>
    <td>Bogotá</td>
    <td>Managua</td>
    <td>01/01/2020</td>
    <td>12:00</td>
    <td>Ubicación de destino inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td></td>
    <td>Medellín</td>
    <td>Londres</td>
    <td>01/01/2020</td>
    <td>12:00</td>
    <td>Ubicación de destino inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td>6- Test FechaExisteIda</td>
    <td>Bogotá</td>
    <td>Medellín</td>
    <td>99/99/9999</td>
    <td>12:00</td>
    <td>Fecha de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td></td>
    <td>Bucaramanga</td>
    <td>Cali</td>
    <td>00/00/0000</td>
    <td>12:00</td>
    <td>Fecha de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td>7- Test HoraExisteIda</td>
    <td>Cali</td>
    <td>Bucaramanga</td>
    <td>01/12/2019</td>
    <td>99:00</td>
    <td>Hora de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td></td>
    <td>Miami</td>
    <td>Madrid</td>
    <td>15/01/2020</td>
    <td>25:25</td>
    <td>Hora de vuelo inválida. Por favor escoja una de las opciones</td>
  </tr>
  <tr>
    <td>8- Test AllCorrectIda</td>
    <td>Madrid</td>
    <td>Miami</td>
    <td>30/12/2019</td>
    <td>3:00</td>
    <td>Todo Correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>Medellín</td>
    <td>Bogotá</td>
    <td>05/1/2020</td>
    <td>5:00</td>
    <td>Todo Correcto</td>
  </tr>
</table>