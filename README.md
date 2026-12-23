# A Unix-like shell in C++23

An interactive shell built for the [CodeCrafters shell challenge](https://codecrafters.io/challenges/shell). The [command loop](src/main.cpp) handles five built-ins, looks up executables in `PATH` and runs external commands.

## Try a session

```text
$ type echo
echo is a shell builtin
$ cd /tmp
$ pwd
/tmp
$ echo hello world
hello world
$ exit
```

Try `type ls` to see which executable the shell finds on your machine. Then run `ls -la` to list the current directory.

## How a command runs

- The read–eval–print loop splits the input on spaces and checks the first word against `echo`, `exit`, `type`, `pwd` and `cd`.
- Built-ins run in the shell process. This lets a directory change made by `cd` persist when the next command runs.
- For an external command, the shell searches directories in `PATH` in order and checks that a candidate is a regular file with execute permission. It then passes the command string to `std::system`.

The parser supports simple space-separated arguments. Quoting, pipelines and redirection are outside its current scope. External commands pass through the host shell, so use trusted input.

## Build and run

Use Linux or macOS with CMake 3.13+, a C++23 compiler and vcpkg. Set `VCPKG_ROOT` to your vcpkg installation. The [CMake target](CMakeLists.txt) links against readline. Install the readline development package on your system before building.

From the root of the repository, run the [build helper](your_program.sh).

```bash
./your_program.sh
```

To configure, build and launch separately, run the same steps by hand.

```bash
cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE="${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
cmake --build build
./build/shell
```

The vcpkg manifest is in [vcpkg.json](vcpkg.json). The CodeCrafters runner uses its own build configuration.

## Contributing

Small pull requests with an example command and its expected output are welcome. For unexpected behavior, include the operating system and the steps to reproduce it in an issue.
