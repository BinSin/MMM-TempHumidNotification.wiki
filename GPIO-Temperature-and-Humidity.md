## I2C enable
```
sudo raspi-config
Interface 에서 I2C 활성화
```

## i2ctemp.c
```
// 1초마다 온도, 습도를 체크하는 프로그램
#include <stdio.h>
#include <errno.h>
#include <unistd.h>
#include <stdlib.h>
#include <wiringPi.h>
#include <wiringPiI2C.h>
#define ADDR 0x40
double cTemp(int sensorTemp) //HTU21D가 보낸 데이터를 
//썹씨 온도 값으로 반환하는 함수
{
double tSensorTemp = sensorTemp / 65536.0;
return -46.85 + (175.72 * tSensorTemp);
}

double cHumid(int sensorHumid) //HTU21D가 보낸 데이터를 
//습도 값으로 변환하는 함수
{
double tSensorHumid = sensorHumid / 65536.0;
return -6.0 + (125.0 * tSensorHumid);
}
int main(void)
{
unsigned int x;
int fd;
unsigned char buf[4];
unsigned int temp, humid;

if (wiringPiSetup () == -1) //wiringPi를 초기화한다.
return 1;

if((fd = wiringPiI2CSetup(ADDR)) < 0) //i2c를 읽어오기 위한
// 초기화과정
{
fprintf(stderr, "Unable to open i2c device: %s\n",strerror(errno));
exit(-1);
}

while(1){
FILE *fp;
fp = fopen("TempAndHumid.js", "w");

wiringPiI2CWrite(fd, 0xF3); //i2c가 연결된 장비에게 온도 데이터를
// 전송하라는 명령을 입력
delay(100);
x = read(fd, buf, 3); //날라온 값을 buf 배열에 집어넣고 반환된 
//값의 개수를 x에게 보낸다.
if(x!=3) //반환값이 3이 아니면 디버깅을 위해 buf배열의 
//내용을 출력한다.

printf("%4d %02X %02X %02X\n", x, buf[0], buf[1], buf[2]);

temp = (buf[0] << 8 | buf[1]) & 0xFFFC; 
wiringPiI2CWrite(fd, 0xF5);

fprintf(fp "%0.1f ", cTemp(temp));
delay(100);

x = read(fd, buf, 3);
if(x!=3)
printf("%4d %02X %02X %02X\n", x, buf[0], buf[1], buf[2]);

humid = (buf[0] << 8 | buf[1]) & 0xFFFC;
fprintf(fp, "%0.2f", cHumid(humid));

fclose(fp);

delay(1000);
}
return 0;
}
```

