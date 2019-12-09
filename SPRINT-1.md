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

### Built Sub system image:

![](https://github.com/B-division-2019-2020-odd/Repo-11/blob/master/Screenshot%20(54).png?raw=true)

### Sprint 1: Testing Phase
### Functionality Test Report:
|Functions|Planned input|Test procedure|Expected Output|Pass\Fail|
|--|--|--|--|--|
|Color sensor|Color sensor detects red ,green and blue color when the respective color coupon is inserted|Using liquidcrystal.h|Display "WELCOME" for 3 seconds, "Insert coupon" for 3 seconds and "THANK YOU" for 3 seconds|Pass|

### Integration test results:
To build this system the foam sheet is cut into exact dimensions and the LCD display is fit into the sheet and color sensor is attached to the backside of the space made for inserting coupon.

