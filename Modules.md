Modules are groups of related commands with specific values for a certain use case or quality level.

Modules are used in presets to set quality levels and can also be used in your `custom.cfg` to customize your config easily without searching for individual console variable values. Since they act like normal commands, they can also be used in console to easily change game settings.

## Network modules

### Packet rate

Controls how fast you send and receive from the server.

* **`packet_rate_congestion`**: A lower packet rate for congested network, usually WiFI
* **`packet_rate_standard`**: The standard 66 packet rate which is the maximum for all normal servers.
* **`packet_rate_high`**: A higher 133 packet rate for modded servers with a high tickrate.

### Snapshots

Controls how reliable to consider the snapshots you receive from the server to apply client side smoothing between snapshot receives.

* **`snapshots_unreliable`**: Heavily protects against packet loss by using every 3rd snapshot
* **`snapshots_safe`**: Safest option with minimal snapshot delay by using every other snapshot
* **`snapshots_balanced`**: Even less snapshot delay with unreliable snapshot fallback to prevent infrequent packet loss issues
* **`snapshots_lan`**: Very reliant on snapshots by using every snapshot. Only use on LAN.

### Packet size

Controls how big packets are and how they are split up/compressed

* **`packet_size_conservative`**: Uses a smaller, safe packet size that should be able to be processed by most routers, even lower end ones
* **`packet_size_lowend`**: Uses big single packets while avoiding compression unless needed to avoid splitting up packets. This minimizes computations done on packets before sending.
* **`packet_size_minimal`**: This minimizes data usage by aggressively compressing packets and avoiding splitting packets (which have more data size overhead than a single packet).
* **`packet_size_balanced`**: Uses a reasonably large packet size limit that should work with most routers except the lowest end ones.
* **`packet_size_large`**: Uses big single packets with no compression for high end, fast (100Mbps+ upload) connections

### Upload

Controls how fast packets are sent to the server.

Measure your upload speed at [speedtest.net](http://www.speedtest.net/). Take around 80% of that. The highest-valued preset below that 80% value is your safest bet.

E.g. for 1.6Mbps upload speed: 80% of 1.6Mbps is 1.28Mbps. The highest preset below 1.28Mbps is **`upload=.7Mbps`**.

* **`upload=0.7Mbps`**
* **`upload=1.57Mbps`**: default
* **`upload=6.2Mbps`**
* **`upload=8.4Mbps`**
* **`upload~10Mbps`**
* **`upload~100Mbps`**
* **`upload~1GMbps`**
* **`upload~10Gbps`**

### Level of detail

Controls how detailed objects are and how decorations fade in.

* **`lod_very_low`**: Low object detail. Decorations are never drawn.
* **`lod_low`**: Low object detail. Decorations pop in quickly.
* **`lod_medium`**: Low object detail. Decorations fade in gradually.
* **`lod_medium_high`**: Medium object detail. Decorations fade in gradually.
* **`lod_high `**: Forces high object detail independent of distance. Decorations fade out only when very far away.

### Lighting

Controls lighting fidelity: dynamic lights, how detailed lighting is, phong, rimlights, light averaging, lightwarps, and ambient boost.

* **`lighting_very_low`**: No dynamic lights. Very undetailed lighting. No averaging, lightwarps, phong, rimlights or ambient boost.
* **`lighting_low`**: No dynamic lights. Undetailed lighting. No averaging, lightwarps, phong, rimlights or ambient boost.
* **`lighting_medium`**: No dynamic lights. No averaging, lightwarps, phong, rimlights or ambient boost.
* **`lighting_medium_high`**: No dynamic lights. No averaging or lightwarps.
* **`lighting_high`**: Some dynamic lights. Detailed lighting. No averaging or lightwarps.
* **`lighting_very_high`**: Some dynamic lights. Detailed lighting.
* **`lighting_ultra`**: A lot of dynamic lights. Extremely detailed lighting. Extra ambient boost.

### Shadows

Controls shadow quality.

* **`shadows_off`**: No shadows.
* **`shadows_very_low`**: Up to 12 blob shadows.
* **`shadows_low`**: Up to 18 blob shadows.
* **`shadows_medium`**: Up to 18 proper shadows.
* **`shadows_medium_high`**: Up to 18 Proper shadows with perfect clipping.
* **`shadows_high`**: Up to 18 pretty high resolution shadows.
* **`shadows_ultra`**: Up to 32 pretty extreme resoultion shadows.