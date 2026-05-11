# -PID-KONTROLL-MAGLEV-PROTOT-P-
ELEKTROMANYETİK ALANLAR TEORİSİ PID KONTROLLÜ MAGLEV PROTOTİPİ
/********** PINLER **********/
#define HALL_PIN A0
#define MOSFET_PIN 9

/********** PID PARAMETRELERİ **********/
float Kp = 2.6;     // Oransal
float Ki = 0.5;      // İntegral
float Kd = 0.3;      // Türev

/********** DEĞİŞKENLER **********/
int setPoint = 655;          // Hedef konum (ayarlanacak)
float error, lastError = 0;
float integral = 0;
float derivative;
float pidOutput;

unsigned long lastTime = 0;
const int sampleTime = 10;   // ms

/********** PWM SINIRLARI **********/
const int pwmMin = 0;
const int pwmMax = 220;

/********** FILTRE **********/
int filteredValue = 0;

void setup() {
  pinMode(MOSFET_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {

  unsigned long now = millis();
  if (now - lastTime >= sampleTime) {
    lastTime = now;

    /***** HALL SENSÖR OKUMA (FİLTRELİ) *****/
    int rawValue = analogRead(HALL_PIN);
    filteredValue = (filteredValue * 0.7) + (rawValue * 0.3);

    /***** PID HESABI *****/
    error = setPoint - filteredValue;
    integral += error;
    integral = constrain(integral, -300, 300);  // anti-windup

    derivative = error - lastError;
    pidOutput = (Kp * error) + (Ki * integral) + (Kd * derivative);

    pidOutput = constrain(pidOutput, pwmMin, pwmMax);
    analogWrite(MOSFET_PIN, pidOutput);

    lastError = error;

    /***** DEBUG *****/
    Serial.print("Sensor: ");
    Serial.print(filteredValue);
    Serial.print(" | PWM: ");
    Serial.println(pidOutput);
  }
}
