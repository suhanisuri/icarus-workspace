ICARUS OBC CHALLENGE REPORT 
Suhani Suri - 251580050110


During the first phase of getting the project to build , after pulling the image from docker , after running the “make” command , I encountered an error :
-L./lib/static -lobc_physics -lm
/usr/bin/ld: cannot find -lobc_physics: No such file or directory

Individual components were successfully compiled but at the final stage libobc_physics was not found And the obc_sim was not getting generated like mentioned in the instructions pdf . 
So I checked the makefile which was searching for a library obc_physics inside lib/static/ via : LDFLAGS := -L./lib/static -lobc_physics -lm

 But on listing the contents of lib/static using : 
ls -la lib/static
 it was not found . 
Then I looked for the library in the entire project and found that it does exist but just in lib and not lib/static/ : 
find . -name "*obc_physics*"
./include/obc_physics.h
./lib/libobc_physics.a
./lib/obc_physics_build.c
Before changing anything , to confirm how it was actually supposed to be created , I looked for references to it in the project and found that the Dockerfile creates : 
./Dockerfile:20: && ar rcs lib/libobc_physics.a ...
So it is supposed to belong inside  lib/ while the makefile keeps looking in lib/static/
I simply corrected the path where the makefile was looking for it by changing : 
LDFLAGS := -L./lib/static -lobc_physics -lm	
To 
LDFLAGS := -L./lib/ -lobc_physics -lm

This needed to be corrected because on not being able to access the obc_physics library , 
Linker failed at the final stage and obc_sim was not generated . Changing the library search path successfully allowed to complete the build . 

Once the simulation began running , a segmentation fault was encountered at tick 1026 . 
So I started stracing backwards
Inspected temp_copy and found : 
size_t gate = 2U;
size_t shifted = temp + gate;
uint16_t copy_len = (uint16_t) (32 - temp);
and 
if (shifted < gate) {
    memcpy(frame.dest, source, copy_len);
}
Temp is int16_t temp which can be positive or negative but shifted is size_t shifted which is an unsigned integer type . So a negative value could become a very large positive unsigned number
And also  : uint16_t copy_len = (uint16_t)(32 - temp);
Here if temp was more negative like -97 then 32-(-97) = 129 bytes being potentially copeid but we had uint8_t source[128] and uint8_t dest[SESOR_COPY_DEST] which means that sizes mattered. 
On inspecting temp_guarded_copy and tracing the value of temp , It was coming from thermal_buffer.current_raw  . And on checking where current_raw was being updated , I found that the actual temperature was coming from thermal_model_sample(state->tick) . 
The temperature model was : 
double value = 8.0 + 26.0 * sin(phase - 1.1);
return (int16_t) value;
So current_raw was an integer temperature varying with each tick . 
Added a temporary print in temp_copy.c before any calc : 
printf("tick=%u temp=%d shifted=%zu copy_len=%u\n",
state->tick, temp, shifted, copy_len);
On running the simulation again and now observing , 
Received a warning at tick 16 :  “Sensor copy canary modified at tick 16”
Canary is like guard around the buffer which would change only when something writes beyond the end of the buffer.
I found #define SENSOR_COPY_DEST 16
Which means dest can only hold 16 bytes , rest is canary. But memcpy() doesn’t check whether dest has enough space . So it keeps writing beyond it too . Hence canary is overwritten . 

Like when temp was -2 shifted=0 , gate =2 at tick 261 for example . Then the condition if(shifted<gate) is checked which returns true and memcpy() happens with copy_len=34 which overwrites the canary . but Its not the same for every negative temperature . Like at temp = -3 , we get a huge unsigned value which makes the condition false . 
And also noticed some very large values for shifted like 184467…… when temp was negative which were around 2^64 which is the value of a 64 bit unsigned integer as expected before .  It was necessary to investigate this as shifted was not just being printed , it was being used in calculations for the sensor buffer copy in the file temp_copy.c
Also noticed values like when shifted=35 , copy_len= 65535 which meant here it was being wrapped into an unsigned 16 bit value.  
So It was like at some points the program was being told to copy around 65535 bytes into the buffer which cannot hold that much . Hence resulting in a buffer overflow . 
Same behavior was noticed being repeated in the further orbits . Which meant that the same calculation was being repeated and memory corruption began way earlier not at tick 1026 . 
Which means that in calculations negative temperature was being used to calculate shifted and the negative result was being converted to unsigned resulting in huge numbers 
So I changed how the value was being converted and represented as required . 
size_t gate = 2U;
size_t shifted = temp + gate;
uint16_t copy_len = (uint16_t) (32 - temp);
to 
size_t gate = 2U;
int shifted = temp + (int)gate;
int copy_len = 32 - (int)temp;
size_t idx;

and 

if (shifted < gate) {
    memcpy(frame.dest, source, copy_len);
}
To 
if (shifted < (int)gate && copy_len <= SENSOR_COPY_DEST) {
    memcpy(frame.dest, source, (size_t)copy_len);
}
printf("tick=%u temp=%d shifted=%d copy_len=%d\n",
       state->tick, temp, shifted, copy_len);

So addressed both incorrect unsigned conversion and unsafe copy length .
This needed to be done because if the same wrong values kept being calculated , then in the systems mechanisms could be triggered unnecessarily . 
Eg : Even if temp was normal , if it showed a huge number like 184467…. The cubesat could detect overheating or extremely cold conditions , trigger warnings or safety actions , enable or disable other subsystems .





