# Data-Logger-de-Temperatura-Infravermelha-com-MLX90614-e-EEPROM
O ThermoLog 2H é um programa para Arduino que monitora a temperatura de uma máquina, sem contato, durante 2 horas, usando o sensor infravermelho MLX90614. As leituras são gravadas na EEPROM do Arduino, então os dados continuam salvos mesmo sem energia e podem ser exportados depois para gerar gráficos.

```c++
#include <Wire.h>
#include <Adafruit_MLX90614.h>
#include <EEPROM.h>

Adafruit_MLX90614 mlx = Adafruit_MLX90614();
// ---------- Configuração ----------
const float EMISSIVITY = 0.95;
const unsigned long MONITOR_TIME_MS = 7200000UL;   // 2 horas
const unsigned long LIVE_PRINT_INTERVAL = 1000;    // mostra leitura ao vivo a cada 1 s

// ---------- Estrutura da EEPROM ----------
// Cada registro = 2 bytes: (temperatura + 100) * 50  -> resolução de 0,02 °C
// 0xFFFF = célula vazia (valor nunca gerado por uma leitura válida)
const uint16_t EMPTY = 0xFFFF;
const uint16_t RECORD_SIZE = sizeof(uint16_t);
const uint16_t MAX_RECORDS = EEPROM.length() / RECORD_SIZE;

// Intervalo mínimo que ainda cobre as 2 horas com a memória disponível
const unsigned long SAVE_INTERVAL_MS = (MONITOR_TIME_MS + MAX_RECORDS - 1) / MAX_RECORDS;

uint16_t recordsWritten = 0;
bool memoryFull = false;
unsigned long nextSaveTime = 0;
unsigned long lastLivePrint = 0;

// ---------- Conversões ----------
uint16_t encodeTemp(float t) {
  float v = (t + 100.0) * 50.0;
  if (v < 0) v = 0;
  if (v > 65534) v = 65534;
  return (uint16_t)(v + 0.5);
}

float decodeTemp(uint16_t raw) {
  return raw / 50.0 - 100.0;
}

// ---------- EEPROM ----------
void loadCount() {
  recordsWritten = 0;
  while (recordsWritten < MAX_RECORDS) {
    uint16_t raw;
    EEPROM.get(recordsWritten * RECORD_SIZE, raw);
    if (raw == EMPTY) break;
    recordsWritten++;
  }
  memoryFull = (recordsWritten >= MAX_RECORDS);
}

void saveReading(float temp) {
  if (isnan(temp)) {
    Serial.println("Leitura invalida do sensor, registro ignorado.");
    return;
  }
  if (memoryFull) return;

  uint16_t raw = encodeTemp(temp);
  EEPROM.put(recordsWritten * RECORD_SIZE, raw);   // put() só grava se o valor mudou
  recordsWritten++;

  Serial.print("Registro ");
  Serial.print(recordsWritten);
  Serial.print("/");
  Serial.println(MAX_RECORDS);

  if (recordsWritten >= MAX_RECORDS) {
    memoryFull = true;
    Serial.println("Memoria cheia. Gravacao concluida. Envie 'D' para exportar.");
  }
}

void dumpAllReadings() {
  Serial.println("tempo(s);objeto(C)");
  for (uint16_t i = 0; i < recordsWritten; i++) {
    uint16_t raw;
    EEPROM.get(i * RECORD_SIZE, raw);

    float seconds = (i * SAVE_INTERVAL_MS) / 1000.0;
    Serial.print(seconds, 1);
    Serial.print(";");
    Serial.println(decodeTemp(raw), 2);
  }
}

void clearEEPROM() {
  for (int i = 0; i < EEPROM.length(); i++) {
    EEPROM.update(i, 0xFF);
  }
  recordsWritten = 0;
  memoryFull = false;
  nextSaveTime = millis();     // reinicia a contagem do experimento
  Serial.println("EEPROM limpa! Nova gravacao iniciada.");
}

// ---------- Comandos ----------
void handleSerial() {
  while (Serial.available()) {
    char cmd = Serial.read();
    if (cmd == 'D' || cmd == 'd') {
      dumpAllReadings();
    } else if (cmd == 'C' || cmd == 'c') {
      clearEEPROM();
    }
  }
}

// ---------- Setup / Loop ----------
void setup() {
  Serial.begin(115200);

  if (!mlx.begin()) {
    Serial.println("Erro ao conectar ao sensor MLX90614!");
    while (1);
  }

  // Só grava a emissividade se for diferente (evita desgastar a EEPROM do sensor)
  if (fabs(mlx.readEmissivity() - EMISSIVITY) > 0.005) {
    mlx.writeEmissivity(EMISSIVITY);
    Serial.println("Emissividade alterada. Desligue e religue o sensor para aplicar.");
  }

  loadCount();

  Serial.println("Sensor MLX90614 conectado!");
  Serial.print("Emissivity = "); Serial.println(mlx.readEmissivity());
  Serial.print("Capacidade da EEPROM: "); Serial.print(MAX_RECORDS); Serial.println(" registros");
  Serial.print("Intervalo de gravacao: "); Serial.print(SAVE_INTERVAL_MS / 1000.0, 2); Serial.println(" s");
  Serial.print("Registros ja gravados: "); Serial.println(recordsWritten);
  Serial.println("Comandos: 'D' para exportar dados | 'C' para limpar EEPROM");
  Serial.println("===============================================");

  nextSaveTime = millis();
}

void loop() {
  unsigned long now = millis();

  // Gravação no intervalo fixo (sem delay, sem acumular atraso)
  if (!memoryFull && (long)(now - nextSaveTime) >= 0) {
    nextSaveTime += SAVE_INTERVAL_MS;
    saveReading(mlx.readObjectTempC());
  }

  // Leitura ao vivo no monitor serial
  if (now - lastLivePrint >= LIVE_PRINT_INTERVAL) {
    lastLivePrint = now;
    Serial.print("Objeto = ");
    Serial.print(mlx.readObjectTempC());
    Serial.println(" *C");
  }

  handleSerial();
}
```
