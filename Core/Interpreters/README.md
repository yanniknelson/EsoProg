# Adding a language to EsoProg

This walkthrough adds **Tally**, a small text language. `+` increments a
counter, `.` prints its value, and whitespace is ignored. The program `++.`
should print `2`. You can get this working without writing a parser or a
custom window.

## 1. Add the language to the menu

In [ELanguages.h](../LanguageHelpers/ELanguages/Src/ELanguages.h), extend
the list (note the backslash after `x(Brainfck)`):

```cpp
#define ELANGUAGES(x) \
    x(Piet)           \
    x(Brainfck)       \
    x(Tally)
```

`CEsoProg::CreateMenuBar` builds the **Language** menu from this list.
Selecting Tally will still use the null runtime until step 4.

## 2. Implement one instruction at a time

Create `Core/Interpreters/TallyInterpreter/Src/TallyRuntime.h`:

```cpp
#pragma once

#include <CRuntime.h>    // for CRuntime
#include <ELanguages.h>  // for ELanguages

#include <string>        // for std::string
#include <vector>        // for std::vector

class CTallyRuntime : public CRuntime<char>
{
public:
    using CRuntime<char>::CRuntime;

    ELanguages::Enum GetRuntimeLanguage() const override
    {
        return ELanguages::Tally;
    }

    std::vector<std::string> GetSupportedFileTypes() const override
    {
        return { ".txt" };
    }

    void CacheState() override {}
    void RenderWindows() override {}

private:
    unsigned int m_count = 0;

    void OnSourceSet() override {}
    void ResetImplementation() override { m_count = 0; }
    void OnInput(int) override {}

    char StepExecution_Internal() override
    {
        char op;
        if (!(m_code >> op))
            return 'E';

        if (op == '+')
            ++m_count;
        else if (op == '.')
            m_rOutputStream << m_count;
        else
            return '?';

        return op;
    }

    bool ShouldEnd(const char& rToken) override
    {
        return rToken == 'E' || rToken == '?';
    }
};
```

[CRuntime](../LanguageHelpers/IRuntime/Src/CRuntime.h) writes each returned
token to **Execution History**, including `E` (end of source) or `?` (invalid
instruction). Only program output goes to `m_rOutputStream`. Don't loop over
the whole program here: the [worker](../../App/Src/Main.cpp) calls the same
step for both **Run** and **Step**.

On reset, [IRuntime](../LanguageHelpers/IRuntime/Src/IRuntime.h) first
rewinds the source through `ResetCodeStream()` (which calls `OnSourceSet()`
in `CRuntime`), then calls `ResetImplementation()` and clears both streams
used for output and history. Reset the counter here, not in the constructor
alone: the app reuses the runtime.

## 3. Include the interpreter in the build

1. Copy [Build-NullInterpreter.lua](NullInterpreter/Build-NullInterpreter.lua)
   to `TallyInterpreter/Build-TallyInterpreter.lua` in this directory.
   Change the project name to `TallyInterpreter`. Keep `kind "None"` because
   this example is header-only.
2. In the root [Build.lua](../../Build.lua), add this line to the
   `Core/Interpreters` group:
   `include "Core/Interpreters/TallyInterpreter/Build-TallyInterpreter.lua"`.
3. Add `"%{wks.location}/Core/Interpreters/TallyInterpreter/Src",` to
   `includedirs` in [Build-EsoProg.lua](../../App/Build-EsoProg.lua).
   If you add `.cpp` files, use `kind "StaticLib"` instead and add the project
   to the app's `links`, as for [BrainFck][brainfck-build].

## 4. Connect the menu to the runtime

In [EsoProg.h](../../App/Src/EsoProg.h), include `<TallyRuntime.h>` and
add this member next to `m_brainFckRuntime`:

```cpp
CTallyRuntime m_tallyRuntime{
    m_sync, m_outputStream, m_executionHistoryStream
};
```

In [EsoProg.cpp](../../App/Src/EsoProg.cpp), add a case before `default`
in `CEsoProg::SetCurrentLanugage` (spelled that way in the source):

```cpp
case (ELanguages::Tally):
{
    m_pRuntime = &m_tallyRuntime;
    newName += " - Tally";
    break;
}
```

The code after the switch requests a reset and updates the file filter
and window title. Use `.txt` for now: `PreFileLoad` and `LoadFile` treat
other extensions as images. Changing the filter alone won't load a new
text extension.

## 5. Try it

Regenerate the project files and build as described in the
[project README](../../README.md). Select **Tally** from the **Language**
menu, enter `++.` in the **Code Editor** and press **Run**.

- **Program Output** should show `2`. **Execution History** should show
  `+`, `+`, `.`, then `E` on separate lines.
- Run the same program again. The output should still be `2`, not `4` or `22`.
- Run `+?.`. History should stop at `?` with no output.

## Going further

For a language with loops, see how [BrainFckRuntime][brainfck] parses the
source in `OnSourceSet()` and steps through the result. It also shows how
to request character input with `m_waitingForCharInput`, consume it in
`OnInput()`, and snapshot memory in `CacheState()` for display in
`RenderWindows()`. For image input, see [PietRuntime][piet].

[brainfck-build]: BrainFckInterpreter/Build-BrainFckInterpreter.lua
[brainfck]: BrainFckInterpreter/Src/BrainFckRuntime.cpp
[piet]: PietInterpreter/Src/PietRuntime.cpp
