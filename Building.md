It is also possbile to build your own version of Agility Design, if you so desire.

### Prerequisites

To build Agility Design, you have to have `Less` and `Clean-CSS` installed via `npm`. If not already installed, run the following command:

```
# npm install -g less less-plugin-clean-css
```

### With Clean-CSS optimization

To compress the entire library into a single `.css`-file, run the included `build.sh` script:

```
$ ./build.sh
```

### Without Clean-CSS optimization

If you do not want to use the Clean-CSS library, building will still be possible, but with a potential latency penalty, as the resulting file will be larger. To build without Clean-CSS, run the following command inside the root of the project.

```
$ lessc less/agility-design.less css/agility-design.min.css
```