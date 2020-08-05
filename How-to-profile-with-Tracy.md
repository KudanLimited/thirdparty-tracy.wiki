# Profiling with Tracy
Tracy is a useful markup-based profiling library that can be used to examine the performance of your code in real time. It can give more detailed information over statistical profilers like Instruments or VTune.

## Markup-based profiling
Statistical profilers (gprof, etc) profile applications by regularly pausing code execution and counting which functions the program is spending most time in at every pause.

Tracy, however, uses manual code markup with macros to push counters onto the stack and report elapsed time back to the debugger. These counters are efficient and should not adversely affect runtime in any but the most taxing cases.

Some markup of high level functions may already be present in the repo you are working on (KdSlamOne), but you will most likely need to add your own temporary markup to examine performance of your code.

## How to enable Tracy within KdBuild repos
1. Add Tracy as a dependency to `CMakeLists.txt`:
```
SET(KD_CONFIG_LINKS_PROJECT
    ...
    Tracy[07cfa6c8501783062319a1064c154bb8f8c0d9ec]
)
```

2. Tracy is disabled by default, with all markup compiled down to no-ops. To enable, compile your code with the `TRACY_ENABLE` define set to 1:
```
// You'll need to use /DTRACY_ENABLE=1 instead on Windows.
cmake -DKD_CMD_FLAGS="-DTRACY_ENABLE=1" ..
make -j
```

3. Install required dependencies on your dev machine.
- On macOS, you need capstone, glfw, and freetype:
    ```
    brew install capstone
    brew install glfw
    brew install freetype
    ```

4. Navigate to the Tracy library and build the profiler.
```
cd Libraries/Tracy--41972f62a3/Repository/profiler/build/unix
make -j -f release.mk
```

5. Run the profiler.
```
./Tracy-release
```

6. Run the program you wish to profile.

7. The profiler should automatically discover the program, provided it is running on the same network.

8. Select the running program in the profiler GUI to open the realtime profiler.

## Basic code markup

1. Add the required header to the file containing your function:
```
#include <Tracy.hpp>
```

2. Use `ZoneScoped` to profile the time taken within a function:
```
void func()
{
    ZoneScoped;

    ...
}
```

3. Other functions are available. See More Information for complete documentation.

## More Information
Further documentation about using the library can be found here:
https://github.com/wolfpld/tracy/releases/download/v0.6.3/tracy.pdf