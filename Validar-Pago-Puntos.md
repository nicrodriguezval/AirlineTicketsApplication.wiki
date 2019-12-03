En el método **validarPagoPuntos** tenemos las siguientes posibilidades:

<table>
  <tr>
    <td>validarRedimirPuntos</td>
    <td>F</td>
    <td>V</td>
  </tr>
  <tr>
    <td><strong>Resultado</strong></td>
    <td>F</td> 
    <td>V</td>
  </tr>
</table>

Cabe aclarar que las demás funciones de control, como "validarLongitudPassword" y similares son controladas por Validar Registro, ya que se trabaja con un Registro el cual se quiere pagar redimiendo puntos.

Así que, con base en esta función podemos proponer las siguientes **Pruebas Funcionales**:
<table>
  <tr>
    <td><strong>Prueba</strong></td>
    <td><strong>puntos usuario</strong></td>
    <td><strong>precio reserva</strong></td>
    <td><strong>iva reserva</strong></td>
    <td><strong>Resultado Esperado</strong></td>
  </tr>
  <tr>
    <td>1 - Test PuntosNoSuficientes</td>
    <td>1015</td>
    <td>1604.95</td>
    <td>322.05</td>
    <td>Los puntos no son suficientes</td>
  </tr>
  <tr>
    <td></td>
    <td>1</td>
    <td>672.26</td>
    <td>127.74</td>
    <td>Los puntos no son suficientes</td>
  </tr>
  <tr>
    <td></td>
    <td>-1</td>
    <td>1293.27</td>
    <td>245.73</td>
    <td>Los puntos no son suficientes</td>
  </tr>
  <tr>
    <td></td>
    <td>117012</td>
    <td>98330.25</td>
    <td>18682.75</td>
    <td>Los puntos no son suficientes</td>
  </tr>
  <tr>
    <td></td>
    <td>700</td>
    <td>9000</td>
    <td>810</td>
    <td>Los puntos no son suficientes</td>
  </tr>
  <tr>
    <td>2 - Test AllCorrect</td>
    <td>20000</td>
    <td>1</td>
    <td>10</td>
    <td>Todo correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>499</td>
    <td>359</td>
    <td>77</td>
    <td>Todo correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>901</td>
    <td>900.25</td>
    <td>0.75</td>
    <td>Todo correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>12000</td>
    <td>777</td>
    <td>49</td>
    <td>Todo correcto</td>
  </tr>
  <tr>
    <td></td>
    <td>1945</td>
    <td>1937</td>
    <td>7</td>
    <td>Todo correcto</td>
  </tr>
</table>
