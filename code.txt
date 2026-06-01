#include <ESP8266WiFi.h>
#include <DHT.h>

// --- WiFi ---
const char* ssid = "ornoev";
const char* password = "11111111";

// --- Веб-сервер ---
#include <ESP8266WebServer.h>
ESP8266WebServer server(80);

// --- Шаговый двигатель 28BYJ-48 + ULN2003 ---
#define IN1 D5
#define IN2 D6
#define IN3 D7
#define IN4 D8

int stepDelay = 4;  // Задержка между шагами (мс)

const int stepSequence[8][4] = {
  {1,0,0,0}, {1,1,0,0}, {0,1,0,0}, {0,1,1,0},
  {0,0,1,0}, {0,0,1,1}, {0,0,0,1}, {1,0,0,1}
};

// --- DHT11 ---
#define DHTPIN D4       // GPIO2
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// --- Датчик дождя (Water Sensor) ---
#define WATER_SENSOR_PIN A0

// --- Состояние крышки ---
// false = открыта, true = закрыта
bool lidClosed = false;

// --- Позиции мотора ---
#define STEPS_FOR_180 2048

// --- Пороги для растения ---
const float TEMP_MIN = 5.0;
const float TEMP_MAX = 35.0;
const float HUMIDITY_MIN = 20.0;
const float HUMIDITY_MAX = 90.0;
const int RAIN_DRY_MAX = 100;
const int RAIN_HEAVY_MIN = 150;

// =====================================
void setup() {
  Serial.begin(115200);
  delay(500);

  // WiFi
  WiFi.begin(ssid, password);
  Serial.println();
  Serial.print("Подключение к WiFi: ");
  Serial.println(ssid);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi подключён!");
  Serial.print("IP адрес: ");
  Serial.println(WiFi.localIP());

  // Шаговый двигатель
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  releaseMotor();

  // DHT11
  dht.begin();

  // Веб-сервер
  server.on("/", handleRoot);          // главная страница
  server.on("/data", handleDataJSON);  // JSON с данными датчиков
  server.onNotFound(handleNotFound);

  server.begin();
  Serial.println("HTTP сервер запущен");

  lidClosed = false;
  Serial.println("Крышка: открыта");
}

void loop() {
  server.handleClient();

  // Читаем датчики
  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();
  int rainValue = analogRead(WATER_SENSOR_PIN);

  if (isnan(humidity) || isnan(temperature)) {
    // Ошибка DHT — пропускаем цикл
    return;
  }

  // Решение: закрыть или открыть крышку
  bool shouldClose = shouldCloseLid(temperature, humidity, rainValue);

  if (shouldClose && !lidClosed) {
    Serial.println(">>> Закрываю крышку (опасные условия)");
    rotateSteps(STEPS_FOR_180);  // закрываем
    lidClosed = true;
  } else if (!shouldClose && lidClosed) {
    Serial.println(">>> Открываю крышку (условия нормальные)");
    rotateSteps(-STEPS_FOR_180); // открываем
    lidClosed = false;
  }

  delay(2000);  // не слишком часто читаем DHT11
}

// ===================== ЛОГИКА ЗАКРЫТИЯ =====================
bool shouldCloseLid(float temp, float hum, int rain) {
  if (temp > TEMP_MAX) return true;       // слишком жарко
  if (temp < TEMP_MIN) return true;       // слишком холодно
  if (hum < HUMIDITY_MIN) return true;    // слишком сухо
  if (hum > HUMIDITY_MAX) return true;    // слишком влажно
  if (rain > RAIN_HEAVY_MIN) return true; // сильный дождь
  return false;
}

// ===================== ФУНКЦИИ МОТОРА =====================
void rotateSteps(int steps) {
  int direction = (steps > 0) ? 1 : -1;
  int absSteps = abs(steps);

  for (int i = 0; i < absSteps; i++) {
    int stepIndex = (i * direction) % 8;
    if (stepIndex < 0) stepIndex += 8;

    digitalWrite(IN1, stepSequence[stepIndex][0]);
    digitalWrite(IN2, stepSequence[stepIndex][1]);
    digitalWrite(IN3, stepSequence[stepIndex][2]);
    digitalWrite(IN4, stepSequence[stepIndex][3]);

    delay(stepDelay);
    yield();
  }

  releaseMotor();
}

void releaseMotor() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

// ===================== ВЕБ-СТРАНИЦА =====================
void handleRoot() {
  String html = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Умный цветочный горшок</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      margin: 0;
      padding: 20px;
      text-align: center;
    }
    h1 {
      color: #2e7d32;
    }
    .card {
      background: #fff;
      border-radius: 10px;
      padding: 20px;
      max-width: 400px;
      margin: 0 auto 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    }
    .value {
      font-size: 28px;
      font-weight: bold;
      color: #333;
    }
    .label {
      color: #666;
      margin-top: 5px;
    }
    .status {
      font-size: 18px;
      margin-top: 10px;
    }
    .ok { color: #2e7d32; }
    .danger { color: #c62828; }
  </style>
</head>
<body>
  <h1>Умный цветочный горшок</h1>

  <div class="card">
    <div class="label">Температура</div>
    <div class="value" id="temp">--</div>
    <div class="label">°C</div>
  </div>

  <div class="card">
    <div class="label">Влажность воздуха</div>
    <div class="value" id="hum">--</div>
    <div class="label">%</div>
  </div>

  <div class="card">
    <div class="label">Датчик дождя</div>
    <div class="value" id="rain">--</div>
    <div class="label">(аналог)</div>
  </div>

  <div class="card">
    <div class="label">Статус крышки</div>
    <div class="value" id="lid">--</div>
    <div class="status" id="statusText"></div>
  </div>

  <script>
    function loadData() {
      fetch('/data')
        .then(r => r.json())
        .then(d => {
          document.getElementById('temp').textContent = d.temp.toFixed(1);
          document.getElementById('hum').textContent = d.hum.toFixed(1);
          document.getElementById('rain').textContent = d.rain;

          const lidText = d.lidClosed ? 'Закрыта' : 'Открыта';
          document.getElementById('lid').textContent = lidText;

          const statusEl = document.getElementById('statusText');
          if (d.lidClosed) {
            statusEl.textContent = 'Крышка закрыта из-за опасных условий';
            statusEl.className = 'status danger';
          } else {
            statusEl.textContent = 'Условия нормальные, крышка открыта';
            statusEl.className = 'status ok';
          }
        })
        .catch(e => {
          console.error('Ошибка загрузки данных:', e);
        });
    }

    // Первый запрос сразу после загрузки страницы
    loadData();
    // Автообновление каждые 5 секунд
    setInterval(loadData, 5000);
  </script>
</body>
</html>
)rawliteral";

  server.send(200, "text/html; charset=utf-8", html);
}

void handleDataJSON() {
  float humidity = dht.readHumidity();
  float temperature = dht.readTemperature();
  int rainValue = analogRead(WATER_SENSOR_PIN);

  if (isnan(humidity) || isnan(temperature)) {
    humidity = 0;
    temperature = 0;
  }

  String json = "{";
  json += "\"temp\":" + String(temperature) + ",";
  json += "\"hum\":" + String(humidity) + ",";
  json += "\"rain\":" + String(rainValue) + ",";
  json += "\"lidClosed\":" + String(lidClosed ? "true" : "false");
  json += "}";

  server.send(200, "application/json", json);
}

void handleNotFound() {
  server.send(404, "text/plain", "Not found");
}