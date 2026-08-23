<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2. Solución Propuesta</h1>
<h2>2.1 Restricciones de diseño identificadas</h2>
<ul>
<li><strong>Técnicas:</strong> el tamaño físico del ESP32 DevKit resultó ser una restricción relevante: al montarlo en la protoboard, el módulo ocupaba tantas filas de pines que solo quedaba una fila libre de un solo lado, dificultando el cableado hacia el resto de sensores y actuadores. Esto obligó a pasar parte del cableado por debajo del propio ESP32 para poder conectar todos los componentes sin usar una segunda protoboard adicional para el ESP32.</li>
</ul>
<h2>2.2 Arquitectura propuesta</h2>
<h3>Diagrama de bloques (Hardware y Software)</h3>
<pre><code class="language-mermaid">flowchart TD
    subgraph HW["Hardware"]
        ESP[ESP32 DevKit]
        HC[HC-SR04 - Nivel de agua]
        DHT[DHT22 - Temperatura / Humedad]
        LDR[LDR - Radiación solar]
        BMP[BMP280 - Presión atmosférica]
        FLOW[YF-S201 - Caudal]
        LCD[LCD1602 I2C - Visualización]
        LEDS[LEDs verde/amarillo/rojo - Semáforo de alerta]
        BUZ[Buzzer - Alarma sonora]
    end

    subgraph SW["Firmware ESP32"]
        ADQ[Módulo de Adquisición de Datos]
        FUS[Módulo de Lógica de Fusión y Alertas]
        VIS[Módulo de Visualización]
        ALM[Módulo de Alarma física]
    end

    HC --&gt; ADQ
    DHT --&gt; ADQ
    LDR --&gt; ADQ
    BMP --&gt; ADQ
    FLOW --&gt; ADQ
    ADQ --&gt; FUS
    FUS --&gt; VIS
    FUS --&gt; ALM
    VIS --&gt; LCD
    ALM --&gt; LEDS
    ALM --&gt; BUZ

    classDef hw fill:#1e293b,stroke:#38bdf8,stroke-width:1px,color:#f1f5f9;
    classDef sw fill:#1c1917,stroke:#facc15,stroke-width:1px,color:#f1f5f9;
    class ESP,HC,DHT,LDR,BMP,FLOW,LCD,LEDS,BUZ hw;
    class ADQ,FUS,VIS,ALM sw;
</code></pre>
<p><strong>Descripción de bloques:</strong></p>
<ul>
<li><em>Adquisición de datos:</em> lee periódicamente nivel de agua (HC-SR04), temperatura/humedad (DHT22), radiación solar (LDR), presión atmosférica (BMP280) y pulsos de caudal (YF-S201).</li>
<li><em>Lógica de fusión y alertas:</em> combina las variables ambientales e hidráulicas para determinar el estado de riesgo (normal / precaución / crítico), implementando la "lógica de fusión de señales" que pide el reto.</li>
<li><em>Visualización:</em> muestra las variables en tiempo real en el LCD1602.</li>
<li><em>Alarma física:</em> activa el semáforo de LEDs y el buzzer según el nivel de riesgo calculado, cumpliendo la restricción de notificación in situ sin redes de comunicación.</li>
</ul>
<h2>2.3 Desarrollo teórico modular</h2>
<h3>Criterios de diseño establecidos</h3>
<ul>
<li><strong>Bajo costo:</strong> uso de sensores comerciales económicos y ESP32 como único microcontrolador.</li>
<li><strong>Bajo consumo:</strong> todos los periféricos de lógica/sensado operan a 3.3V; solo HC-SR04 y LCD requieren 5V (VIN), minimizando el consumo total (~240 mA pico aproximado con un LED encendido).</li>
<li><strong>Robustez de cableado:</strong> separación de rieles de alimentación (3.3V / 5V) sobre tierra común, para evitar acoplamientos entre sensores de distinto voltaje.</li>
<li><strong>Independencia de red:</strong> todo el procesamiento y la alerta ocurren localmente en el ESP32 (edge processing), sin depender de conectividad Wi-Fi/celular para notificar.</li>
<li><strong>Modularidad por sensor:</strong> cada sensor se integra como un módulo independiente de adquisición, facilitando reemplazo o escalado futuro.</li>
</ul>
<h3>Diagramas UML (basados en el código real)</h3>
<p>El firmware está escrito en C/C++ estilo Arduino (procedural, sin clases propias), así que un único diagrama de clases no alcanza a mostrar bien su comportamiento. Por eso se documentan tres vistas complementarias: estructura, comportamiento en tiempo de ejecución y lógica de decisión, todas construidas a partir de las funciones y constantes reales del <code>.ino</code>.</p>
<h4>a) Diagrama de clases (estructura, notación UML clásica)</h4>
<p>Los módulos del firmware se modelan como clases estáticas (agrupan funciones y constantes relacionadas), y se incluyen las clases reales de las librerías con las que interactúan:</p>
<pre><code class="language-mermaid">classDiagram
    class ModuloAdquisicion {
        -TRIG_PIN : int
        -ECHO_PIN : int
        -DHT_PIN : int
        -LDR_PIN : int
        -FLOW_PIN : int
        +medirDistanciaCM() float
        +calcularNivelPct(distanciaCM: float) float
        +leerCaudalLmin(intervaloMs: ulong) float
        +calcularRadiacionPct() float
        +leerPresionHPa() float
    }
    class ModuloFusion {
        -NIVEL_ALERTA_PCT : float
        -NIVEL_CRITICO_PCT : float
        -CAUDAL_ANOMALO_LMIN : float
        +calcularIndiceEvaporacion(tempC: float, humedadPct: float, radiacionPct: float) float
        +evaluarAlerta(nivelPct: float, indiceEvaporacion: float, caudalLmin: float) NivelAlerta
    }
    class ModuloSalidas {
        -LED_VERDE : int
        -LED_AMARILLO : int
        -LED_ROJO : int
        -BUZZER_PIN : int
        +actualizarSalidas(alerta: NivelAlerta) void
        +mostrarLCD(nivelPct, tempC, presionHPa, radiacionPct, caudalLmin, alerta) void
    }
    class NivelAlerta {
        &lt;&lt;enumeration&gt;&gt;
        NORMAL
        ADVERTENCIA
        CRITICO
    }
    class DHTesp {
        +getTempAndHumidity() TempAndHumidity
    }
    class Adafruit_BMP280 {
        +readPressure() float
    }
    class LiquidCrystal_I2C {
        +print(texto) void
        +setCursor(col, fila) void
    }

    ModuloAdquisicion ..&gt; DHTesp : usa
    ModuloAdquisicion ..&gt; Adafruit_BMP280 : usa
    ModuloAdquisicion --&gt; ModuloFusion : entrega lecturas
    ModuloFusion --&gt; NivelAlerta : produce
    ModuloFusion --&gt; ModuloSalidas : entrega estado
    ModuloSalidas ..&gt; LiquidCrystal_I2C : usa

    classDef mod fill:#1e293b,stroke:#38bdf8,stroke-width:1px,color:#f1f5f9;
    classDef lib fill:#1c1917,stroke:#facc15,stroke-width:1px,color:#f1f5f9;
    class ModuloAdquisicion,ModuloFusion,ModuloSalidas,NivelAlerta mod;
    class DHTesp,Adafruit_BMP280,LiquidCrystal_I2C lib;
</code></pre>
<h4>b) Diagrama de secuencia (comportamiento en un ciclo del <code>loop()</code>)</h4>
<p>Muestra cómo interactúan los sensores y los módulos en cada ciclo de lectura (cada <code>INTERVALO_LECTURA_MS</code>):</p>
<pre><code class="language-mermaid">sequenceDiagram
    participant L as loop()
    participant HC as HC-SR04
    participant DHT as DHT22
    participant BMP as BMP280
    participant LDR as LDR
    participant FL as Sensor Caudal (ISR)
    participant F as ModuloFusion
    participant S as ModuloSalidas

    L-&gt;&gt;HC: medirDistanciaCM()
    HC--&gt;&gt;L: distanciaCM
    L-&gt;&gt;L: calcularNivelPct(distanciaCM)
    L-&gt;&gt;DHT: getTempAndHumidity()
    DHT--&gt;&gt;L: tempC, humedadPct
    L-&gt;&gt;BMP: readPressure()
    BMP--&gt;&gt;L: presionHPa
    L-&gt;&gt;LDR: calcularRadiacionPct()
    LDR--&gt;&gt;L: radiacionPct
    L-&gt;&gt;FL: leerCaudalLmin(intervaloMs)
    FL--&gt;&gt;L: caudalLmin
    L-&gt;&gt;F: calcularIndiceEvaporacion(tempC, humedadPct, radiacionPct)
    F--&gt;&gt;L: indiceEvaporacion
    L-&gt;&gt;F: evaluarAlerta(nivelPct, indiceEvaporacion, caudalLmin)
    F--&gt;&gt;L: alerta
    L-&gt;&gt;S: actualizarSalidas(alerta)
    L-&gt;&gt;S: mostrarLCD(...)
</code></pre>
<p>El conteo de pulsos del sensor de caudal (<code>isrPulsoCaudal()</code>) no ocurre dentro de este ciclo, sino que corre en segundo plano como una interrupción (<code>attachInterrupt</code> sobre <code>FLOW_PIN</code>), y <code>leerCaudalLmin()</code> solo lee el acumulado. Esto forma parte del criterio de diseño de adquisición asíncrona.</p>
<h4>c) Diagrama de actividades (lógica de fusión, <code>evaluarAlerta()</code>)</h4>
<p>Este es el corazón del reto: cómo se combinan las señales (nivel, evaporación, caudal) para decidir el nivel de alerta:</p>
<pre><code class="language-mermaid">flowchart TD
    A[Inicio: nivelPct, indiceEvaporacion, caudalLmin] --&gt; B{"¿nivelPct &lt; 0?"}
    B -- Sí --&gt; N1[Retornar NORMAL&lt;br/&gt;sin lectura válida de HC-SR04]
    B -- No --&gt; C["consumoAnomalo = caudalLmin &gt; CAUDAL_ANOMALO_LMIN"]
    C --&gt; D{"¿nivelPct ≤ NIVEL_CRITICO_PCT?"}
    D -- Sí --&gt; R1[CRITICO]
    D -- No --&gt; E{"¿nivelPct ≤ NIVEL_ALERTA_PCT&lt;br/&gt;Y indiceEvaporacion &gt; 70?"}
    E -- Sí --&gt; R1
    E -- No --&gt; F{"¿nivelPct ≤ NIVEL_ALERTA_PCT&lt;br/&gt;Y consumoAnomalo?"}
    F -- Sí --&gt; R1
    F -- No --&gt; G{"¿nivelPct ≤ NIVEL_ALERTA_PCT&lt;br/&gt;O indiceEvaporacion &gt; 70&lt;br/&gt;O consumoAnomalo?"}
    G -- Sí --&gt; R2[ADVERTENCIA]
    G -- No --&gt; R3[NORMAL]

    classDef estado fill:#1e293b,stroke:#38bdf8,stroke-width:1px,color:#f1f5f9;
    classDef critico fill:#3f1d1d,stroke:#f87171,stroke-width:1px,color:#fecaca;
    classDef advertencia fill:#3f2e0f,stroke:#facc15,stroke-width:1px,color:#fde68a;
    classDef normal fill:#14261a,stroke:#4ade80,stroke-width:1px,color:#bbf7d0;
    class A,C estado;
    class R1 critico;
    class R2 advertencia;
    class R3,N1 normal;
</code></pre>
<h3>Esquemático de hardware</h3>
<p>No se generó un esquemático formal (tipo KiCad/Fritzing); el diseño se validó primero en simulación (Wokwi) y luego se replicó físicamente. La simulación se organizó en dos buses de alimentación claramente separados:</p>
<ul>
<li><strong>Bus 5V:</strong> sensor ultrasónico (HC-SR04), LCD1602, LEDs y buzzer.</li>
<li><strong>Bus 3.3V:</strong> DHT22, LDR y el proxy del BMP280.</li>
</ul>
<p>Como Wokwi no incluye de forma nativa el BMP280 ni el sensor de caudal YF-S201/ZJ-S201, en la simulación se reemplazaron por componentes equivalentes en comportamiento eléctrico: un <strong>potenciómetro</strong> como proxy del BMP280 (salida analógica variable, igual que el patrón de lectura I2C que luego se reemplazó en el prototipo físico) y un <strong>pulsador</strong> como proxy del sensor de caudal (generación de pulsos digitales, misma lógica que el conteo de pulsos por interrupción usado en el código real). Por esto existen dos versiones del firmware: <code>sketch.ino</code> (simulación, con potenciómetro y pulsador) y la versión para el prototipo físico documentada en la sección 6.5, que usa los sensores reales (BMP280 por I2C y YF-S201/ZJ-S201 por interrupción), sin cambios en la lógica de fusión ni en los pines usados.</p>
<p>A continuación la tabla de conexiones equivalente al esquemático:</p>

Componente | Pin componente | Pin ESP32 | Alimentación
-- | -- | -- | --
HC-SR04 | TRIG | GPIO 5 (D5) | VCC → VIN (5V), GND → riel negativo
HC-SR04 | ECHO | GPIO 18 (D18) | (sin alimentación propia)
DHT22 | DATA (+ pull-up 10kΩ a 3.3V) | GPIO 15 (D15) | VCC → 3.3V, GND → riel negativo
LDR (módulo LM393) | AO | GPIO 35 (D35) | VCC → 3.3V, GND → riel negativo (DO sin usar)
BMP280 | SDA / SCL (I2C, addr 0x76) | GPIO 21 (D21) / GPIO 22 (D22) | VCC → 3.3V, GND → riel negativo
LCD1602 + I2C | SDA / SCL (bus compartido con BMP280) | GPIO 21 (D21) / GPIO 22 (D22) | VCC → VIN (5V), GND → riel negativo
LED verde | Ánodo (+ resistencia 220Ω) | GPIO 25 (D25) | Cátodo → riel negativo
LED amarillo | Ánodo (+ resistencia 220Ω) | GPIO 26 (D26) | Cátodo → riel negativo
LED rojo | Ánodo (+ resistencia 220Ω) | GPIO 27 (D27) | Cátodo → riel negativo
Buzzer | Terminal + | GPIO 33 (D33) | Terminal − → riel negativo
YF-S201 (caudal) | Señal (pull-up interno) | GPIO 32 (D32) | VCC/GND → riel VIN según datasheet (3.5–24V)


<h2>6.3 Guía de conexiones (equivalente a esquemático, ver tabla en sección 2.3)</h2>
<h2>6.4 Montaje físico</h2>
<ul>
<li>Carcasa: recipiente plástico hermético que contiene las dos protoboards y el ESP32.</li>
<li>Sensor ultrasónico (HC-SR04): montado hacia el lateral derecho de la carcasa, orientado hacia la superficie del agua.</li>
<li>LCD1602: visible en la parte superior de la carcasa, junto al DHT22.</li>
<li>Sensor de caudal (YF-S201): conectado en línea entre dos tramos de manguera, por donde circula el agua de prueba.</li>
<li><em>(Insertar aquí las fotos del montaje simulado en Wokwi y del prototipo físico armado)</em></li>
</ul>
<h2>6.5 Código fuente</h2>
<p>Existen dos versiones del firmware, ambas con la misma lógica de fusión y los mismos pines:</p>
<ul>
<li><strong><code>sketch.ino</code> (simulación en Wokwi):</strong> usa un potenciómetro como proxy del BMP280 y un pulsador como proxy del sensor de caudal, porque Wokwi no tiene esas piezas nativamente disponibles.</li>
<li><strong>Versión para el prototipo físico real (a continuación):</strong> usa los sensores reales, BMP280 por I2C y el sensor de caudal por pulsos (YF-S201/ZJ-S201) por interrupción.</li>
</ul>
<p>El código ya está comentado en su totalidad (incluye explicación de pines, librerías requeridas, parámetros físicos ajustables del tanque, y notas de diseño como el uso de GPIO15 en vez de GPIO4 para el DHT22 por timeouts observados en Wokwi, y la advertencia de que el índice de evaporación es una estimación heurística y no una medición meteorológica certificada):</p>
<pre><code class="language-cpp">/*
  Challenge#1 - Internet de las Cosas
  Sistema IoT de monitoreo y alerta de escasez de agua - Sabana Centro (Cundinamarca)
  Universidad de La Sabana, 2026-2

  * VERSIÓN PARA EL PROTOTIPO FÍSICO REAL *
  (la versión de simulación en Wokwi está en sketch.ino; usa un potenciómetro
  como proxy del BMP280 y un pulsador como proxy del sensor de caudal, porque
  Wokwi no tiene esas piezas nativas. Aquí se usan los sensores reales.)

  Componentes:
  - HC-SR04       : nivel de agua (distancia a la superficie del tanque/reservorio)
  - Sensor de caudal por pulsos ZJ-S201 (equivalente al YF-S201, misma fórmula): flujo en L/min y
                     volumen acumulado. Cable de señal al mismo pin que se usó
                     en la simulación (GPIO 32) — el firmware NO cambia respecto
                     a la simulación para esta parte, solo cuenta pulsos.
  - DHT22         : temperatura y humedad relativa
  - LDR (módulo LM393 + GL5528): proxy de radiación solar (lux -&gt; % de intensidad)
  - BMP280        : presión atmosférica real, por I2C (reemplaza al potenciómetro
                     que se usaba solo en la simulación)
  - LCD1602 I2C   : visualización en tiempo real, rota cada 4s entre 3 pantallas:
                     (1) nivel/temperatura, (2) presión/radiación, (3) caudal/volumen
  - LEDs verde/amarillo/rojo: alarma visual tipo semáforo
  - Buzzer        : alarma sonora física (obligatoria, sin red de comunicaciones)

  Librerías requeridas (Arduino IDE Library Manager):
  - "DHT sensor library for ESPx" (beegee-tokyo)
  - "LiquidCrystal I2C" (Frank de Brabander / John Rickman)
  - "Adafruit BMP280 Library"
  - "Adafruit Unified Sensor" (dependencia de la anterior)
*/

#include &lt;Wire.h&gt;
#include &lt;LiquidCrystal_I2C.h&gt;
#include "DHTesp.h"
#include &lt;Adafruit_BMP280.h&gt;

// ---------- Pines ----------
#define TRIG_PIN      5
#define ECHO_PIN      18
#define DHT_PIN       15   // Ver nota en README: en Wokwi el GPIO4 daba TIMEOUT, se migró a 15
#define LDR_PIN       35
#define FLOW_PIN      32   // Señal de pulsos del sensor de caudal (ZJ-S201 (o YF-S201, son equivalentes) u otro)
#define LED_VERDE     25
#define LED_AMARILLO  26
#define LED_ROJO      27
#define BUZZER_PIN    33

// I2C compartido por LCD1602 y BMP280 (pines por defecto del ESP32)
#define I2C_SDA_PIN   21
#define I2C_SCL_PIN   22

// Dirección I2C del BMP280: 0x76 si el pin SDO está a GND (o sin conectar en
// la mayoría de módulos), 0x77 si SDO está a VCC. Verificar con su módulo.
#define BMP280_ADDR   0x76

// ---------- Parámetros físicos del sistema (ajustar según el tanque real) ----------
const float ALTURA_TANQUE_CM  = 100.0;  // altura total del tanque/reservorio
const float NIVEL_ALERTA_PCT  = 30.0;   // % de nivel bajo el cual se activa ADVERTENCIA
const float NIVEL_CRITICO_PCT = 15.0;   // % de nivel bajo el cual se activa CRITICO

// Factor de conversión típico del sensor ZJ-S201 (o YF-S201, son equivalentes): frecuencia(Hz) = 7.5 * Q(L/min)
// Verificar y ajustar este valor contra el datasheet del sensor real que consigan.
const float FACTOR_PULSOS_POR_HZ = 7.5;
const float CAUDAL_ANOMALO_LMIN  = 15.0; // umbral para detectar consumo/fuga anómala

DHTesp dht;
LiquidCrystal_I2C lcd(0x27, 16, 2);
Adafruit_BMP280 bmp;

unsigned long ultimaLectura = 0;
const unsigned long INTERVALO_LECTURA_MS = 2000;

volatile unsigned long pulsosCaudal = 0;
float volumenAcumuladoL = 0.0;

enum NivelAlerta { NORMAL, ADVERTENCIA, CRITICO };

void IRAM_ATTR isrPulsoCaudal() {
  pulsosCaudal++;
}

void setup() {
  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_AMARILLO, OUTPUT);
  pinMode(LED_ROJO, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  pinMode(FLOW_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(FLOW_PIN), isrPulsoCaudal, FALLING);

  dht.setup(DHT_PIN, DHTesp::DHT22);

  Wire.begin(I2C_SDA_PIN, I2C_SCL_PIN);

  if (!bmp.begin(BMP280_ADDR)) {
    Serial.println("ERROR: no se detecto el BMP280. Revisar cableado I2C y direccion (0x76/0x77).");
  } else {
    // Configuracion recomendada por Adafruit para monitoreo ambiental normal
    bmp.setSampling(Adafruit_BMP280::MODE_NORMAL,
                     Adafruit_BMP280::SAMPLING_X2,
                     Adafruit_BMP280::SAMPLING_X16,
                     Adafruit_BMP280::FILTER_X16,
                     Adafruit_BMP280::STANDBY_MS_500);
  }

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Iniciando...");
  lcd.setCursor(0, 1);
  lcd.print("Reto IoT - Agua");
  delay(2000);
  lcd.clear();
}

// ---------- Sensor de nivel (HC-SR04) ----------
float medirDistanciaCM() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duracion = pulseIn(ECHO_PIN, HIGH, 30000); // timeout 30ms (~5 m)
  if (duracion == 0) return -1; // sin lectura válida
  return duracion * 0.0343 / 2.0;
}

float calcularNivelPct(float distanciaCM) {
  if (distanciaCM &lt; 0) return -1;
  float nivelCM = ALTURA_TANQUE_CM - distanciaCM;
  nivelCM = constrain(nivelCM, 0, ALTURA_TANQUE_CM);
  return (nivelCM / ALTURA_TANQUE_CM) * 100.0;
}

// ---------- Sensor de caudal (conteo de pulsos) ----------
// Cuenta los pulsos acumulados desde la última lectura y los convierte a
// L/min con la fórmula estándar de un sensor de efecto Hall tipo ZJ-S201 (o YF-S201, son equivalentes).
// También integra el volumen acumulado en litros.
float leerCaudalLmin(unsigned long intervaloMs) {
  noInterrupts();
  unsigned long pulsos = pulsosCaudal;
  pulsosCaudal = 0;
  interrupts();

  float intervaloSeg = intervaloMs / 1000.0;
  float frecuenciaHz = pulsos / intervaloSeg;
  float caudalLmin = frecuenciaHz / FACTOR_PULSOS_POR_HZ;

  volumenAcumuladoL += caudalLmin * (intervaloSeg / 60.0);
  return caudalLmin;
}

// ---------- Radiación solar (proxy con LDR) ----------
float calcularRadiacionPct() {
  int lectura = analogRead(LDR_PIN); // 0-4095 en ESP32
  return (lectura / 4095.0) * 100.0;
}

// ---------- Presión atmosférica (BMP280 real) ----------
float leerPresionHPa() {
  return bmp.readPressure() / 100.0F;
}

// ---------- Índice heurístico de evaporación potencial ----------
// No es una fórmula meteorológica certificada: combina temperatura, humedad
// relativa y radiación solar de forma simplificada (inspirado conceptualmente
// en el método de Hargreaves) para fines de alerta temprana en campo.
// IMPORTANTE para la Wiki: documentar esto como una estimación heurística,
// no como una medición meteorológica validada.
float calcularIndiceEvaporacion(float tempC, float humedadPct, float radiacionPct) {
  float factorTemp      = constrain((tempC - 10.0) / 25.0, 0, 1);        // normaliza 10-35°C
  float factorHumedad   = constrain((100.0 - humedadPct) / 100.0, 0, 1); // menos humedad = más evaporación
  float factorRadiacion = radiacionPct / 100.0;

  float indice = (0.4 * factorTemp + 0.3 * factorHumedad + 0.3 * factorRadiacion) * 100.0;
  return constrain(indice, 0, 100);
}

// ---------- Lógica de fusión ----------
// Combina nivel de agua + índice de evaporación + caudal anómalo para
// decidir el nivel de alerta final.
NivelAlerta evaluarAlerta(float nivelPct, float indiceEvaporacion, float caudalLmin) {
  if (nivelPct &lt; 0) return NORMAL; // sin lectura válida del HC-SR04: evita falsa alarma

  bool consumoAnomalo = caudalLmin &gt; CAUDAL_ANOMALO_LMIN; // posible fuga o consumo excesivo

  if (nivelPct &lt;= NIVEL_CRITICO_PCT ||
      (nivelPct &lt;= NIVEL_ALERTA_PCT &amp;&amp; indiceEvaporacion &gt; 70) ||
      (nivelPct &lt;= NIVEL_ALERTA_PCT &amp;&amp; consumoAnomalo)) {
    return CRITICO;
  }
  if (nivelPct &lt;= NIVEL_ALERTA_PCT || indiceEvaporacion &gt; 70 || consumoAnomalo) {
    return ADVERTENCIA;
  }
  return NORMAL;
}

// ---------- Salidas físicas (in situ, sin red de comunicaciones) ----------
void actualizarSalidas(NivelAlerta alerta) {
  digitalWrite(LED_VERDE,    alerta == NORMAL);
  digitalWrite(LED_AMARILLO, alerta == ADVERTENCIA);
  digitalWrite(LED_ROJO,     alerta == CRITICO);

  switch (alerta) {
    case NORMAL:
      noTone(BUZZER_PIN);
      break;
    case ADVERTENCIA:
      tone(BUZZER_PIN, 1000); // tono continuo de advertencia
      break;
    case CRITICO:
      tone(BUZZER_PIN, 2200, 300); // tono agudo intermitente
      break;
  }
}

// Rota cada 4s entre 3 pantallas: (1) nivel/temperatura, (2) presión/radiación,
// (3) caudal/volumen — para no requerir un botón físico adicional en un LCD 16x2.
void mostrarLCD(float nivelPct, float tempC, float presionHPa, float radiacionPct, float caudalLmin, NivelAlerta alerta) {
  lcd.clear();
  int pantalla = (millis() / 4000) % 3;

  if (pantalla == 0) {
    lcd.setCursor(0, 0);
    lcd.print("N:");
    lcd.print(nivelPct, 0);
    lcd.print("% T:");
    lcd.print(tempC, 1);
    lcd.print((char)223);
    lcd.print("C");

    lcd.setCursor(0, 1);
    switch (alerta) {
      case NORMAL:      lcd.print("Estado: NORMAL"); break;
      case ADVERTENCIA: lcd.print("ALERTA: SEQUIA"); break;
      case CRITICO:     lcd.print("CRITICO!!"); break;
    }

  } else if (pantalla == 1) {
    lcd.setCursor(0, 0);
    lcd.print("Presion:");
    lcd.print(presionHPa, 0);
    lcd.print("hPa");

    lcd.setCursor(0, 1);
    lcd.print("Radiacion:");
    lcd.print(radiacionPct, 0);
    lcd.print("%");

  } else {
    lcd.setCursor(0, 0);
    lcd.print("Caudal:");
    lcd.print(caudalLmin, 1);
    lcd.print("L/m");

    lcd.setCursor(0, 1);
    lcd.print("Vol.acum:");
    lcd.print(volumenAcumuladoL, 1);
    lcd.print("L");
  }
}

void loop() {
  unsigned long ahora = millis();
  if (ahora - ultimaLectura &lt; INTERVALO_LECTURA_MS) return;
  unsigned long intervaloTranscurrido = ahora - ultimaLectura;
  ultimaLectura = ahora;

  float distancia = medirDistanciaCM();
  float nivelPct  = calcularNivelPct(distancia);

  TempAndHumidity datosDHT = dht.getTempAndHumidity();
  float tempC      = datosDHT.temperature;
  float humedadPct = datosDHT.humidity;

  if (isnan(tempC) || isnan(humedadPct)) {
    Serial.print("DHT22 SIN LECTURA VALIDA - Estado: ");
    Serial.println(dht.getStatusString());
  }

  float presionHPa   = leerPresionHPa();
  float radiacionPct = calcularRadiacionPct();
  float indiceEvap   = calcularIndiceEvaporacion(tempC, humedadPct, radiacionPct);
  float caudalLmin   = leerCaudalLmin(intervaloTranscurrido);

  NivelAlerta alerta = evaluarAlerta(nivelPct, indiceEvap, caudalLmin);

  actualizarSalidas(alerta);
  mostrarLCD(nivelPct, tempC, presionHPa, radiacionPct, caudalLmin, alerta);

  Serial.printf(
    "Nivel: %.1f%% | Temp: %.1fC | Hum: %.1f%% | Presion: %.1fhPa | Radiacion: %.1f%% | "
    "IndiceEvap: %.1f | Caudal: %.2fL/min | VolAcum: %.2fL | Alerta: %d\n",
    nivelPct, tempC, humedadPct, presionHPa, radiacionPct, indiceEvap, caudalLmin, volumenAcumuladoL, alerta
  );
}
</code></pre>
<p><em>Nota: si además tienen el <code>sketch.ino</code> de la simulación (con el potenciómetro y el pulsador como proxies), pueden anexarlo también como archivo separado en el repositorio, indicando claramente que es la versión de simulación y remitiendo a esta como la versión del prototipo físico real.</em></p></body></html><!--EndFragment-->
</body>
</html>