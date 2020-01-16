Para comenzar, los vuelos almacenados en la base de datos de la aplicación serán a lo largo del mes de marzo de el año 2020. También vendrán dados en intervalos de 30 minutos por tres horas, en la mañana (6:00 a 9:00 am), la tarde (11:00 a 2:00 pm) y en la noche (7:00 a 10:00 pm). Para cada vuelo se asignará uno de vuelta, 15 días después del vuelo de ida. Se asignará un precio por día y un multiplicador que afecte los precios dependiendo de la hora.

Se van a programar vuelos nacionales como al exterior, todos salen o llegan a Bogotá, cada uno con 5 ciudades para los viajes de ida y vuelta.

**Ciudades para Vuelos Nacionales**
- Medellín (MDE - Aeropuerto José María Córdova)
- Cali (CLO - Aeropuerto Alfonso Bonilla Aragón)
- Barranquilla (BAQ - Aeropuerto Ernesto Cortissoz)
- Leticia (LET - Aeropuerto Alfredo Vásquez Cobo)
- San Andrés (ADZ - Aeropuerto Gustavo Rojas Pinilla)

**Ciudades para Vuelos al Exterior**
- Madrid (MAD - Aeropuerto de Barajas)
- Nueva York (JFK - Aeropuerto John F. Kennedy)
- Ciudad de México (MEX - Aeropuerto Benito Juárez)
- Tokio (HND - Aeropuerto Internacional de Haneda)
- Roma (FCO - Aeropuerto Leonardo da Vinci)

Para facilidad de la base de datos de la aplicación, el código de los aeropuertos será las primeras tres letras de la ciudad (Bogotá - BOG, Cali - CAL, etc...).

Se aproximarán las variaciones en las reservas reales subiendo los precios los fines de semana, y se fijarán los precios de los vuelos más baratos para el mes de marzo y hasta el 15 de abril (para los vuelos de vuelta) [convertidos en dólares](https://www.google.com/search?q=COP+to+USD&rlz=1C1EJFC_enCO807CO807&oq=COP+to+USD&aqs=chrome..69i57.3125j0j1&sourceid=chrome&ie=UTF-8), tomados de [Avianca](https://www.avianca.com/co/es/?gclid=EAIaIQobChMI9N32y8yG5wIVoINaBR1IHwTNEAAYASAAEgIA5PD_BwE&gclsrc=aw.ds) y consultados el 15 de enero de 2020:

<table>
  <tr>
    <td>Vuelo</td>
    <td>Marzo día normal</td>
    <td>Marzo fin de semana</td>
    <td>Abril día normal</td>
    <td>Abril fin de semana</td>
  </tr>
  <tr>
    <td>BOG-MED (Económica)</td>
    <td>27.51</td>
    <td>32.47</td>
    <td>27.51</td>
    <td>77.21</td>
  </tr>
  <tr>
    <td>BOG-MED (Ejecutiva)</td>
    <td>67.34</td>
    <td>73.66</td>
    <td>67.34</td>
    <td>179.41</td>
  </tr>
  <tr>
    <td>MED-BOG (Económica)</td>
    <td>27.48</td>
    <td>27.70</td>
    <td>27.48</td>
    <td>73.85</td>
  </tr>
  <tr>
    <td>MED-BOG (Ejecutiva)</td>
    <td>67.31</td>
    <td>69.26</td>
    <td>67.31</td>
    <td>161.32</td>
  </tr>
  <tr>
    <td>BOG-CAL (Económica)</td>
    <td>37.69</td>
    <td>37.69</td>
    <td>37.69</td>
    <td>37.69</td>
  </tr>
  <tr>
    <td>BOG-CAL (Ejecutiva)</td>
    <td>85.95</td>
    <td>85.95</td>
    <td>85.95</td>
    <td>85.95</td>
  </tr>
  <tr>
    <td>CAL-BOG (Económica)</td>
    <td>37.72</td>
    <td>37.72</td>
    <td>37.72</td>
    <td>38.06</td>
  </tr>
  <tr>
    <td>CAL-BOG (Ejecutiva)</td>
    <td>85.98</td>
    <td>85.98</td>
    <td>85.98</td>
    <td>87.23</td>
  </tr>
  <tr>
    <td>BOG-BAR (Económica)</td>
    <td>40.69</td> 
    <td>45.25</td>
    <td>40.69</td>
    <td>43.27</td>
  </tr>
  <tr>
    <td>BOG-BAR (Ejecutiva)</td>
    <td>83.35</td>
    <td>92.68</td>
    <td>83.35</td>
    <td>87.72</td>
  </tr>
  <tr>
    <td>BAR-BOG (Económica)</td>
    <td>41.60</td>
    <td>63.15</td>
    <td>41.60</td>
    <td>65.95</td>
  </tr>
  <tr>
    <td>BAR-BOG (Ejecutiva)</td>
    <td>84.26</td>
    <td>127.90</td>
    <td>84.26</td>
    <td>133.58</td>
  </tr>
  <tr>
    <td>BOG-LET (Económica)</td>
    <td>70.35</td> 
    <td>77.96</td>
    <td>70.35</td>
    <td>108.69</td>
  </tr>
  <tr>
    <td>BOG-LET (Ejecutiva)</td>
    <td>103.52</td>
    <td>114.71</td>
    <td>103.52</td>
    <td>159.93</td>
  </tr>
  <tr>
    <td>LET-BOG (Económica)</td>
    <td>70.29</td>
    <td>77.90</td>
    <td>70.29</td>
    <td>92.50</td>
  </tr>
  <tr>
    <td>LET-BOG (Ejecutiva)</td>
    <td>103.46</td>
    <td>114.66</td>
    <td>103.46</td>
    <td>136.15</td>
  </tr>
  <tr>
    <td>BOG-SAN (Económica)</td>
    <td></td> 
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-SAN (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>SAN-BOG (Económica)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>SAN-BOG (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-MAD (Económica)</td>
    <td></td> 
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-MAD (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>MAD-BOG (Económica)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>MAD-BOG (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-NUE (Económica)</td>
    <td></td> 
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-NUE (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>NUE-BOG (Económica)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>NUE-BOG (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-CIU (Económica)</td>
    <td></td> 
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-CIU (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>CIU-BOG (Económica)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>CIU-BOG (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-TOK (Económica)</td>
    <td></td> 
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-TOK (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>TOK-BOG (Económica)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>TOK-BOG (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-ROM (Económica)</td>
    <td></td> 
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>BOG-ROM (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ROM-BOG (Económica)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>ROM-BOG (Ejecutiva)</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>