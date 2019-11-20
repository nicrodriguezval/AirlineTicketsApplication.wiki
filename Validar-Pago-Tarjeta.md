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
    <td><strong>Marca Int.</strong></td>
    <td><strong>Nombre titular</strong></td>
    <td><strong>Número</strong></td>
    <td><strong>Mes</strong></td>
    <td><strong>Año</strong></td>
    <td><strong>Número Seguridad</strong></td>
    <td><strong>Resultado Esperado</strong></td>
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