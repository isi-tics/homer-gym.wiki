In this page we explain the desing behind the choice of the Peak and Off-Peak hours.

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#how-were-peak-and-off-peak-hours-chosen">How Were Peak and Off-Peak Hours Chosen?</a>
    </li>
    <li>
      <a href="#what-is-white-tariff">What is White Tariff?</a>
    </li>
    <li><a href="#handling-weekends-and-holidays">Handling Weekends and Holidays</a></li>
  </ol>
</details>


## How Were Peak and Off-Peak Hours Chosen?
<img width="300" alt="image" src="https://github.com/user-attachments/assets/00e5d714-59d5-4140-b9fe-ba09efd0b5d9" />

The definition of `peak`, `intermediate`, and `off-peak` periods in Homer-Gym is based on the Brazilian **White Tariff** model, specifically following the structure adopted by **ENEL São Paulo**.   

This choice was made to ensure that the simulation environment reflects real-world economic signals, allowing the DRL agent to learn strategies that are both technically valid and economically meaningful.

## What is White Tariff?

White Tariff is a time-dependent electricity pricing scheme in Brazil where energy costs vary according to the time of day:

- **Off-Peak** → Lower demand → Lower cost
- **Intermediate** → Transition periods
- **Peak** → High demand → Higher cost

This pricing model is widely used in real distribution systems and directly influences energy consumption and dispatch strategies.

Currently, Enel's operating hours are as follows:

- 17:30h - 20:30 → `Peak hours`
- 16:30 - 17:30 and 20:30 - 21:30 → `Intermediate hours`
- 21:30 - 16:30 of the ffollowing day → `Off-Peak hours`

You can learn more about [Enel's white tariff](https://www.enel.com.br/pt-saopaulo/tarifa-branca) acessing their website.

## Handling Weekends and Holidays

In addition to fixed hourly periods, the environment also considers national holidays.

These days are treated as off-peak conditions, reflecting real tariff policies where demand is typically lower.

In Brazil, there are 12 national holidays where 10 of them have fixed dates, and 2 of them may vary from year to year. Due to this condition, the fixed holidays were retrieved from the `holidays` library, and the variable holidays were implemented based on a specific holiday, as shown below:

1. January 1st - Universal Holiday
2. Carnival - 47 days before Páscoa
3. Good Friday
4. April 21st - Tiradentes
5. May 1st - Worker's Day
6. Corpus Christi - 60 days after Páscoa
7. September 7th - Brazil's Independency Day
8. October 12th - Our Lady of Aparecida
9. November 2nd - All Souls Day
10. November 15th - Proclamation of the Rebuplic
11. November 20th - Black Consciousness Day
12. December 25th - Christmas