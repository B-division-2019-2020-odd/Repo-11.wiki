## Building Phase

### Sub system name:

 User Input

### Fabrication Plan:

Acrylic Sheet for display.

Color sensor for scanning color of coupons.

LCD display.

### Interaction aspect details:

After inserting the coupons the color of the coupon is scanned by color sensor and the output of the color sensor is sent aurdino board which turns on the respective motor of conveyer belt and thus the desired product is dispensed.

### Program:

#include<LiquidCrystal.h>

LiquidCrystal lcd(1, 28, 29, 5, 6, 7);

void setup() {
    lcd.begin(16,2);
}

void loop() {
  lcd.print("WELCOME");
  
  lcd.clear();
  
  delay(3000);
  
  lcd.print("INSERT A COUPON");
  
  lcd.clear();
  
  delay(3000);

  lcd.clear();
  
  lcd.setCursor(2,1);
  
  lcd.print("THANK YOU");
  
  delay(3000);

  lcd.clear();

}

