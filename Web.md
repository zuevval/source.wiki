[JS vs Python для Web?](https://www.linux.org.ru/forum/web-development/15856088) (linux.org.ru, asked Aug 14, 2020)
> Я вспомнил, как 10 лет назад корпрорация добра везде пиарила Python и даже хотела добавить его поддержку на клиенте в Хроме. Тогда бы тебя сумасшедшиим объявили и закидали дерьмом, мол на JS сервера не пишут… А потом появился Node.js. Python хорош своей универсальностью. Он полностью заменил Perl на Linux. Куча всяких тулз на нем написана… Но сейчас каждая вторая вакансия на Python от дебилов, жертв всяких бизнес курсов, которые с помощью нейронок пытаются создать аналог SkyNet

[Layered/n-Tier Architectural pattern (YouTube)](https://www.youtube.com/watch?v=BCXcIllT7Lc)

A *layer* can be thought of as a separate application that ships specific functionality and interacts with the rest of the system via a well-defined interface. <br>
In part, the layered pattern is becoming less popular because its principles and rules are not respected. <br>
Each layer is allowed to respond to one single layer only and send requests to only one layer below (these are **closed layers**).
But sometimes a layer does not change much in the request passing through; in this case, we can make the layer **open** (allow the layer above to bypass it and directly communicate with the layer below). <br>
Variations of the Layered pattern: 2-tier, 3-tier, 4-tier, ... N-tier; all layers closed or some open; some layers may be cacheable. <br>
How to plan for a Layered System? Group functionalities specific to one aspect of the system, e.g. data access components, object relation mappings, etc. - to the data layer, UI components, front-end functionalities - representation layer; business layer, etc. Maybe the services layer. <br>
Always keep layers closed unless there is no other choice.
The messaging mechanism between layers.
One of the approaches is top-down: the request always hits the lowest layer.
Alternative: bottom-up (a request comes from the lowest layer to the highest; common among IoT systems).