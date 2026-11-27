# Cynthia's Chaos

Our submission for the **Cynthia's Gauntlet** hackathon ([https://cynthias-gauntlet.onrender.com/](https://cynthias-gauntlet.onrender.com/)). We went with a team-only setup (`team.json`) using the simulator's baseline battle policy.

## Team Members

| Name | Student Email ID |
| --- | --- |
| `Harshita Raj` | `25f2006409@ds.study.iitm.ac.in` |
| `Amulya Srivastava` | `25f3005397@ds.study.iitm.ac.in` |
| `Aakash Kumar Singh` | `25f3000499@ds.study.iitm.ac.in` |
| `Mohammad Irfan` | `25f3004182@ds.study.iitm.ac.in` |

## Our Team (`team.json`)

- **Slaking**: `strength`, `earthquake`, `ice-punch`, `thunder-punch`
- **Weavile**: `ice-punch`, `night-slash`, `brick-break`, `aerial-ace`
- **Alakazam**: `psychic`, `energy-ball`, `shadow-ball`, `focus-blast`
- **Miltank**: `strength`, `earthquake`, `ice-punch`, `thunder-punch`
- **Ralts**: `psychic`, `thunderbolt`, `shadow-ball`, `magical-leaf`
- **Pichu**: `thunderbolt`, `iron-tail`, `shock-wave`, `charge-beam`

## How to Run Our Solution

1. **Clone the repo**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. **Check `team.json` format (optional)**
   ```bash
   python3 -c "import json; d = json.load(open('team.json')); assert len(d) == 6 and all(len(x['moves']) == 4 for x in d); print('Looks good!')"
   ```

3. **Run in the simulator**
   - Go to [https://cynthias-gauntlet.onrender.com/](https://cynthias-gauntlet.onrender.com/).
   - Set up our 6 Pokémon and moves from `team.json` and run the battle using the default baseline policy.
