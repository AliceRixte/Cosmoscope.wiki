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

polar{
  pos.x += cos(pos.th) * pos.r;
  pos.y += sin(pos.th) * pos.r;
}

circle1{
  pos.r = R1;
  pos.th = OM1;
  polar;
  circle2;
}

circle2{
  pos.r = R2;
  pos.th = OM2;
  polar;
  draw = 1;
}

````