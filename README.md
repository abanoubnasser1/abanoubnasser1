<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <img src="assets/header-light.svg" alt="Abanoub Nasser, computer and control systems engineer" width="100%" />
</picture>

<br />

I'm a Computer and Control Systems engineer from Mansoura University (class of 2024, excellent with honor). I've worked on both ends of the stack: C++ and Qt for an in-vehicle system, and TypeScript web apps with a real database behind them.

**Now learning data engineering**, starting with SQL and database design.

<samp><a href="https://abanoubnasser.com">website</a> · <a href="https://www.linkedin.com/in/abanoubnasser/">linkedin</a> · <a href="mailto:contact@abanoubnasser.com">email</a> · <a href="https://twitter.com/AbanoubNasser_">x</a></samp>

## Projects

### [HarmWare](https://github.com/HarmWare): vehicle platooning on embedded Linux

Graduation project by a team of seven, sponsored by Valeo. Trucks drive as a platoon in the CARLA simulator, while embedded Linux boards run the communication and control for each one. We shared the work across the team, and I took part in:

- **Infotainment:** led the [app](https://github.com/HarmWare/QT-Platoon-Infotainment-) that runs inside the vehicle, working with the teammates who built it with me
- **Control:** responsible for the first PID controller the project started with, then contributed to the [MPC](https://github.com/HarmWare/Platoon-simulation/tree/HEAD/TargetCode/MPC) (model predictive control) that came after it
- **R&D and testing:** research and testing along with the rest of the team

```mermaid
flowchart TD
    sim[CARLA simulator] <-->|MQTT| proxy[C++ proxy]
    proxy <-->|MQTT| ecu[Embedded Linux targets]
    ecu -->|MQTT| ivi[Qt infotainment app]
```

`C++` `Qt` `QML` `MQTT` `PID` `MPC` `Yocto` `Raspberry Pi`

### [Albatal Fashion](https://albatal-fashion.vercel.app): online store for a clothing factory

Arabic storefront for retail customers and wholesale merchants, with an admin dashboard for products, merchants and shipping. Orders are created by Postgres functions, and every table is protected with row-level security. The code is private.

`Next.js` `TypeScript` `Supabase` `PostgreSQL` `Tailwind CSS`

### [abanoubnasser.com](https://github.com/abanoubnasser1/portfolio): my website, open source

Bilingual blog, prices that follow the visitor's country, an in-browser PDF viewer, and a script that generates the site's Google Forms from the same TypeScript definitions the pages use.

`Next.js` `React` `TypeScript` `GSAP` `pdf.js`

### Built at university

| Project | Built with |
| :-- | :-- |
| Premier League database system, a Windows app | C#, SQL |
| Car plate number detection | MATLAB, image processing |
| Line follower robot, with its own PCB | Arduino, Proteus |
| Smart garden system | Sensors, LCD, Proteus |
| Bluetooth football robots, driven from a phone | Android |

## SQL and data

- **Design:** ERD, mapping to tables, normalization, constraints
- **Querying:** joins, subqueries, grouping, ranking functions, pivots, `MERGE`
- **In the database:** views, indexes, stored procedures, functions, triggers
- **In practice:** the schema, order functions, triggers and access policies behind Albatal Fashion, in PostgreSQL

## Tools

- **Languages:** C++, C#, Python, TypeScript, SQL, MATLAB
- **Databases:** SQL Server, PostgreSQL, Supabase
- **Embedded and control:** Qt, MQTT, PID, MPC, Arduino, Proteus
- **Web:** Next.js, React, Tailwind CSS

I'm also a brand designer, and that work lives on [my website](https://abanoubnasser.com/work).
