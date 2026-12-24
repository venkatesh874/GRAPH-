# GRAPH-

A Node.js script to generate backdated Git commits and populate your GitHub contribution graph.

## About

**GRAPH-** lets you create commits on your GitHub profile for dates over the past year, whether you want to fill up your contribution graph or experiment with custom patterns and artwork.

## Getting Started

Follow these steps to bring your contribution graph to life:

### 1. Clone this repository

```bash
git clone https://github.com/venkatesh874/GRAPH-.git
cd GRAPH-
```

### 2. Install the dependencies

```bash
npm install
```

### 3. Generate the commits

```bash
node index.js
```

This creates 100 backdated commits on random dates within the past year and pushes them to `origin`. Make sure your local Git `user.email` matches a verified email on your GitHub account so GitHub counts the contributions.

## Ideas for Customization

- **Custom Patterns:** Map specific `(x, y)` coordinates (week and day of week) to spell out words or draw shapes on your contribution graph.
- **Density Control:** Vary the number of commits per date to control the shade of green.
- **Input Strings:** Convert text strings into `(x, y)` grid coordinates.

## npm Modules Used

- [`jsonfile`](https://www.npmjs.com/package/jsonfile) - Writes the commit timestamp to `data.json`.
- [`moment`](https://www.npmjs.com/package/moment) - Handles date and time manipulation.
- [`simple-git`](https://www.npmjs.com/package/simple-git) - Runs Git `add`, `commit`, and `push` commands from Node.js.
- [`random`](https://www.npmjs.com/package/random) - Generates random week and day offsets for commit dates.
