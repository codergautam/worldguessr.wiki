The minimap is very important to provide a fun and accurate guessing experience. We prefer to use Google Maps tiles, primarily served on the url structure:

```
https://mt{d}.google.com/vt/lyrs=y&x={x}&y={y}&z={z}
```

Property | Description | Possible Values | Example | Use Case
-- | -- | -- | -- | --
d | Subdomain index | 0, 1, 2, 3 | mt0, mt1, mt2, mt3 | Google Maps subdomain for load balancing (handled by tile library)
x | X Coordinate | Any integer | 1325 | Horizontal tile coordinate (handled by tile library)
y | Y Coordinate | Any integer | 3143 | Vertical tile coordinate (handled by tile library)
z | Zoom Level | Any integer | 13 | Zoom level (handled by tile library)
lyrs | Layer Type | Various options | h (roads), m (roadmap), p (terrain), r (altered roadmap), s (satellite), t (terrain only), y (hybrid) | Type of map layer

