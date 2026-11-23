ease in、ease out、linear
好眼熟啊?

眼熟对吧，眼熟就对了！

```
private static double ease(double t, double v) {
t = clamp01(t);
return 1.0 + (v + 1.0) * Math.pow(t - 1.0, 3) + v * Math.pow(t - 1.0, 2);
}
private static double springIn(double s, double start, double end, double v) {
return ease(remap01(s, start, end), v);
}
private static double remap01(double v, double a, double b) {
if (v <= a) return 0.0;
if (v >= b) return 1.0;
return (v - a) / (b - a);
}
private static double clamp01(double v) {
return v < 0.0 ? 0.0 : Math.min(v, 1.0);
}
```


我的意思是说，当你在用AE，或者是？或者是，或者是写一段java的话，想要弹出/弹入动画可以试试这个




