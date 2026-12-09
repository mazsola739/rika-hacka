# Maze Escape Solver

No player was permanently trapped in the making of this solver.

My entry for **[Code In – Way Out: Hack the Maze](https://www.mphacks.hu/codein-wayout/)**, an
online hackathon by Deutsche Telekom IT Solutions (25 June – 5 July 2024), written in TypeScript.
The solver reads a 17×17 maze as XML, plans the fewest actions (steps, trap triggers and district
rotations) that reach the exit, and prints them in the XML format the challenge's test engine
expects.

**Live:** https://mazsola739.github.io/rika-hacka/ (documentation and an interactive replay)

## The task

Three levels of the same maze, each with a new rule:

| Level | Adds              | Actions of the solver |
| ----- | ----------------- | --------------------- |
| 1     | walls             | 11                    |
| 2     | traps             | 17                    |
| 3     | district rotation | 8                     |

The answer had to build and run in the challenge's own Docker image, and the test engine of the
organisers checked it.

## What I built

- **Parsing** reads the whole XML string with regular expressions, so formatting doesn't matter.
- **A\* search** over (cell, orientation of the 9 districts, removed traps). Rotations are only
  planned right before the step that passes through or lands in that district, which keeps the
  search small without losing optimality.
- **Reduced maze:** every district except the player's own can be rotated at any time, so
  reachability only depends on (cell, own district orientation, removed traps). This gives an exact
  "is there a way out" check and a consistent A\* heuristic.

The solver was also run on 450 random mazes. The challenge's test engine accepted every answer;
wherever a brute-force reference could finish (204 mazes), the action count matched the true
minimum. The slowest maze took 195 ms.

## The project page

The page replays the solution of every level step by step, and explains the rules, the algorithm
and the verification. It is plain HTML, CSS and JavaScript, with a light and a dark theme, the
**footer** of my other project pages and a **Contact me** window (the message reaches me through
[Web3Forms](https://web3forms.com)); every link to another site opens in a new tab.

## Built with

TypeScript · Node.js · the challenge's own Docker build and test engine

## Run it

With [Docker](https://www.docker.com), using the challenge's own build (level 1–3, `visualize`
redraws the maze after every action):

```bash
docker build --tag dt_maze_challenge .
docker run --rm -it dt_maze_challenge 3 visualize
```

Without Docker, with [Node.js](https://nodejs.org):

```bash
npm install
npx -p typescript@4.9.5 tsc
node dist/solution.js "$(cat test/example_maze_3.txt)"
```

## Project structure

| Path                                                      | What it is                                                                               |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `src/`                                                    | The solver: `solution.ts` (entry point), `xml2json.ts`, `pathfinder.ts`, `json2xml.ts`   |
| `src.zip`                                                 | The submission: the `src/` folder, zipped                                                |
| `Dockerfile`, `test.zip`, `tsconfig.json`, `package.json` | The challenge's build and test files (unchanged)                                         |
| `test/`                                                   | The challenge's test engine and the three example mazes                                  |
| `docs/index.html`                                         | The project page, served by GitHub Pages                                                 |

Code In – Way Out: Hack the Maze was an online hackathon by Deutsche Telekom IT Solutions. This
repository is one participant's solution, not an official Telekom project.

## Support

If this solver got you out of a maze, you can [sponsor me](https://mazsola739.github.io/mazsola739/support/) 🦄
(GitHub Sponsors). Don't panic: there is always a way out.

## License

The code is under the [MIT License](LICENSE).
