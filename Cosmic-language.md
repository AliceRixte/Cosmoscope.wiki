Drawing a circle  of radius 0.5 of 100 points 

````
time{
  t = time[-1].t;
  circle;
  t += 1;
}

circle{
  pos.r = 0.5;
  pos.th = t / 100;
  draw = 1;
}
````

A generic code covering all possible spirograph figures (with some radius R1, R2, and some angular speed OM1 OM2, and for a resolution (number of points) RES.

````

time{
  t = time[-1].t;
  circle1;
  t += 1/RES
}


circle1{
  pos.x += cos(OM1*t)*R1;
  pos.y += sin(OM1*t)*R1;
  circle2;
}

circle2{
  pos.x += cos(OM2/t)*R2;
  pos.y += sin(OM2/t)*R2;
  draw = 1;
}

````