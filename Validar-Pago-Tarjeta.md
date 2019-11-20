En el método **validarPagoTarjeta** tenemos las siguientes posibilidades:

<table>
  <tr>
    <td>verificarNombreBanco</td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarMarcaInternacional</td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarNombreTitular</td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaTitular</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarNumeroTarjeta</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaTarjeta</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarMarcaInternacional</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarReserva</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarMesExpiracion</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaMesExpiracion</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarAñoExpiracion</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarExistenciaAñoExpiracion</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarNumeroSeguridad</td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td> </td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>verificarTarjeta</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>F</td>
    <td>V</td>
    <td>V</td>
  </tr>
  <tr>
    <td>validarCompra</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td>F</td>
    <td>V</td>
  </tr>
  <tr>
    <td><strong>Resultado</strong></td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>F</td>
    <td>V</td>
  </tr>
</table>

Así que, con base en esta función podemos proponer las siguientes **Pruebas Funcionales**:

<table>
  <tr>
    <td><strong>Prueba</strong></td>
    <td><strong>Id</strong></td>
    <td><strong>Nombre banco</strong></td>
    <td><strong>Marca Internacional</strong></td>
    <td><strong>Nombre titular</strong></td>
    <td><strong>Número</strong></td>
    <td><strong>Mes</strong></td>
    <td><strong>Año</strong></td>
    <td><strong>Número Seguridad</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>1- Test NombreBanco</td>
    <td>1</td>
    <td>-Seleccione una opción-</td>
    <td>AMERICAN EXPRESS</td>
    <td>David</td>
    <td>1234567890123456</td>
    <td>11</td>
    <td>09</td>
    <td>155</td>
    <td>Por favor seleccione un banco verificado</td>
  </tr>
  <tr>
    <td></td>
    <td>2</td>
    <td>-Seleccione una opción-</td>
    <td>MASTERCARD</td>
    <td>Michael</td>
    <td>2938501927592648</td>
    <td>12</td>
    <td>88</td>
    <td>192</td>
    <td>Por favor seleccione un banco verificado</td>
  </tr>
  <tr>
    <td>2- Test MarcaInternacional</td>
    <td>1</td>
    <td>Banco Popular</td>
    <td>-Seleccione una opción-</td>
    <td>Diego</td>
    <td>9988776655443322</td>
    <td>01</td>
    <td>17</td>
    <td>163</td>
    <td>Por favor ingrese una de las marcas de tarjeta registradas</td>
  </tr>
  <tr>
    <td></td>
    <td>3</td>
    <td>AV Villas</td>
    <td>-Seleccione una opción-</td>
    <td></td>
    <td>1324354657687980</td>
    <td>11</td>
    <td>23</td>
    <td>394</td>
    <td>Por favor ingrese una de las marcas de tarjeta registradas</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
asdasd