---
name: Tea Withering Assistant
tools: [ESP32, PlatformIO, Arduino, MQTT, GitHub Actions]
image: /portfolYOU/assets/images/p3/02-device.jpeg
description: A device to detect the optimal moisture level of withering tea.
screenshots:
- src: /assets/images/p3/02-device.jpeg
  alt: Final Prototype
- src: /assets/images/p3/04-survey.jpeg
  alt: Photo at tea estate 
- src: /assets/images/p3/05-teafactory.jpeg
  alt: Tea Estate 
- src: /assets/images/p3/06-survey-team.jpeg
  alt: Survey team
- src: /assets/images/p3/03-team.jpg
  alt: Team photo
- src: /assets/images/p3/01-system_architecture.png
  alt: System Architecture
---

## Tea Withering Assistant
This project was created for SLIOT-2026.
During the tea withering stage, it is important to know when to stop the fans and turn over the leaves. In Sri Lanka, this process currently relies on human supervision, mainly experience and manual checks to determine the optimal state.
The project uses a camera-based device mounted above the tea bed. Every 2 to 5 minutes, the device takes pictures of the tea leaves and sends them to a local or cloud-hosted server. A classification model then determines whether the tea is in the optimal withering condition and sends a notification.

{% include gallery.html images=page.screenshots %}