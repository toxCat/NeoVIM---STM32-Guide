# STM32 NeoVIM Development Environment
### Bare-Metal Embedded C on Ubuntu/Debian — Workflow & Installation Reference

---

## Section 1: Daily Workflow

This section covers everything needed to create, edit, build, flash, and debug STM32 projects
after the environment is set up. Refer to Section 2 if the environment needs to be rebuilt.

---

### 1.1 Key Bindings Reference

| Key | Action |
|-----|--------|
| `Space` | Leader key prefix |
| `\e` | Toggle neo-tree file browser |
| `\ff` | Telescope: fuzzy find files |
| `\fg` | Telescope: live grep across project |
| `\fb` | Telescope: open buffers |
| `\fs` | Telescope: LSP symbols |
| `\tb` | Overseer: run make (build) |
| `\tf` | Overseer: run make flash |
| `\ts` | Toggle serial monitor (picocom) |
| `\or` | Overseer: pick and run a task |
| `\ot` | Overseer: toggle task panel |
| `\db` | DAP: toggle breakpoint |
| `\dr` | DAP: open GDB REPL |
| `\du` | DAP: toggle debug UI |
| `F5` | DAP: start / continue |
| `F10` | DAP: step over |
| `F11` | DAP: step into |
| `F12` | DAP: step out |
| `gd` | LSP: go to definition |
| `gD` | LSP: go to declaration |
| `gr` | LSP: find references |
| `K` | LSP: hover documentation |
| `\rn` | LSP: rename symbol |
| `\ca` | LSP: code action |
| `Ctrl+\` then `Ctrl+n` | Exit terminal mode to normal mode |

---

### 1.2 Creating a New STM32 Project with CubeMX

1. Launch CubeMX:
```bash
~/STM32CubeMX/STM32CubeMX
```

2. Click **Access to MCU Selector**, search for your part (e.g. `STM32F103C8T6`), click **Start Project**

3. Configure pins and peripherals in the Pinout view

4. Click the **Project Manager** tab:
   - Set **Project Name** and **Project Location**
   - Set **Toolchain / IDE** to `Makefile`
   - Under **Code Generator** subtab: check *Generate peripheral initialization as a pair of .c/.h files*

5. Click **Generate Code** — allow firmware package download if prompted

6. Generate the compile database for clangd:
```bash
cd ~/projects/your_project_name
compiledb make
```

7. Open the project in NeoVIM:
```bash
nvim .
```

---

### 1.3 Editing Code

- Use `\e` to open the file tree and navigate to `Core/Src/main.c`
- User code goes between CubeMX markers — **do not edit outside these blocks** or CubeMX will overwrite your changes on regeneration:
```c
/* USER CODE BEGIN */
  // your code here
/* USER CODE END */
```
- LSP completions appear automatically as you type
- `Ctrl+Space` forces completion menu if it does not appear
- `K` over any HAL function shows its documentation inline
- `gd` jumps to the definition of any symbol

---

### 1.4 Building

From inside NeoVIM, press `\tb` — Overseer opens a panel at the bottom showing full compiler output.

From the terminal directly:
```bash
cd ~/projects/your_project_name
make -j$(nproc)
```

Common build errors:
- **arm-none-eabi-gcc not found** — toolchain not in PATH, see Section 2.3
- **No rule to make target** — wrong working directory, must be in project root
- **undefined reference to HAL_xxx** — source file missing from Makefile SOURCES list

---

### 1.5 Flashing Firmware

**ST-Link V2 to BluePill SWD wiring:**

| ST-Link V2 Pin | BluePill Pin | Signal |
|----------------|--------------|--------|
| SWDIO (pin 7) | DIO | Data |
| SWCLK (pin 9) | CLK | Clock |
| GND (pin 4) | GND | Ground |
| 3.3V (pin 8) | 3V3 | Power |

> Do not connect 5V. Power the board from ST-Link 3.3V only during programming.
> BOOT0 jumper must be in position 0 (toward USB connector).

Flash from NeoVIM: `\tf`

Flash from terminal:
```bash
make flash
# or directly:
st-flash write build/firmware.bin 0x08000000
```

Verify ST-Link is detected before flashing:
```bash
st-info --probe
```

---

### 1.6 Debugging with nvim-dap + cortex-debug

1. Start OpenOCD in a separate terminal (leave it running):
```bash
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg
```
Successful output includes:
```
Info : stm32f1x.cpu: hardware has 6 breakpoints, 4 watchpoints
Info : starting gdb server on port 3333
```

2. Open `main.c` in NeoVIM

3. Navigate to the line where you want execution to pause and press `\db` to set a breakpoint
   (a `B` marker appears in the gutter)

4. Press `F5` to launch the debug session — the DAP UI opens automatically showing:
   - **Left panel**: Expressions, Watches, Call Stack, Breakpoints, CPU Registers
   - **Right panel**: Source code with execution cursor
   - **Bottom panel**: DAP Console / GDB output

5. Step controls:
   - `F5` — continue to next breakpoint
   - `F10` — step over (execute current line, stay in function)
   - `F11` — step into (follow function call)
   - `F12` — step out (run to end of current function)

6. To stop debugging: `:lua require("dap").terminate()`

**Changing target for other STM32 families:**

Edit the `configFiles` in `init.lua` to match your chip:

| Family | Target config |
|--------|--------------|
| STM32F1 | `target/stm32f1x.cfg` |
| STM32F4 | `target/stm32f4x.cfg` |
| STM32F7 | `target/stm32f7x.cfg` |
| STM32H7 | `target/stm32h7x.cfg` |

---

### 1.7 Regenerating compile_commands.json

Run this whenever CubeMX regenerates the project (adds new source files or changes includes):
```bash
cd ~/projects/your_project_name
compiledb make
```

Then restart NeoVIM — clangd will re-index automatically.

---

### 1.8 Serial Monitor

Ensure your user is in the dialout group (see Section 2.6). Then from NeoVIM press `\ts`
to open picocom at 115200 baud on `/dev/ttyACM0`.

To use a different port or baud rate, edit the `serial_term` definition in `~/.config/nvim/init.lua`:
```lua
local serial_term = Terminal:new({
  cmd       = "picocom -b 115200 /dev/ttyUSB0",  -- change port/baud here
  direction = "vertical",
  count     = 3,
})
```

To exit picocom: `Ctrl+A` then `Ctrl+X`

---

## Section 2: Installation

> This installation was performed and verified on **Debian 13 (Trixie)**.
> All steps should work identically on Ubuntu 22.04 LTS and later.
> Commands are run as a normal user with sudo access.

---

### 2.1 System Dependencies

```bash
sudo apt update
sudo apt install \
  git curl wget \
  make cmake \
  gcc-arm-none-eabi \
  libnewlib-arm-none-eabi \
  gdb-multiarch \
  openocd \
  stlink-tools \
  bear \
  picocom \
  pipx \
  software-properties-common
```

Symlink gdb-multiarch so cortex-debug finds it:
```bash
sudo ln -s /usr/bin/gdb-multiarch /usr/local/bin/arm-none-eabi-gdb
```

---

### 2.2 compiledb (compile_commands.json generator)

Do not use `pip install` — use pipx to keep the environment clean:
```bash
pipx install compiledb
```

Add pipx bin directory to PATH if not already present:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify:
```bash
which compiledb
compiledb --version
```

---

### 2.3 ARM Toolchain PATH Verification

Confirm the compiler is accessible:
```bash
arm-none-eabi-gcc --version
arm-none-eabi-objcopy --version
```

If not found, check that `gcc-arm-none-eabi` installed correctly:
```bash
dpkg -l | grep arm-none-eabi
```

---

### 2.4 NeoVIM

Install from the official GitHub release (apt version is too old):
```bash
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.appimage
chmod +x nvim-linux-x86_64.appimage
sudo mv nvim-linux-x86_64.appimage /usr/local/bin/nvim
```

Verify version (must be 0.10 or higher, 0.11+ preferred):
```bash
nvim --version
```

---

### 2.5 NeoVIM Configuration

Create config directory:
```bash
mkdir -p ~/.config/nvim/lua
```

Create `~/.config/nvim/init.lua` with the following content.
Back this file up to your Gitea instance after any changes.

```lua
-- Leader key must be set before lazy loads
vim.g.mapleader = " "

-- Bootstrap lazy.nvim
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.loop.fs_stat(lazypath) then
  vim.fn.system({
    "git", "clone", "--filter=blob:none",
    "https://github.com/folke/lazy.nvim.git",
    "--branch=stable", lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

-- Plugins
require("lazy").setup({

  "williamboman/mason.nvim",
  "williamboman/mason-lspconfig.nvim",

  "hrsh7th/nvim-cmp",
  "hrsh7th/cmp-nvim-lsp",
  "hrsh7th/cmp-path",
  "L3MON4D3/LuaSnip",
  "saadparwaiz1/cmp_luasnip",

  { "nvim-treesitter/nvim-treesitter", build = ":TSUpdate" },

  {
    "nvim-neo-tree/neo-tree.nvim",
    dependencies = {
      "nvim-lua/plenary.nvim",
      "nvim-tree/nvim-web-devicons",
      "MunifTanjim/nui.nvim",
    },
  },

  {
    "nvim-telescope/telescope.nvim",
    dependencies = { "nvim-lua/plenary.nvim" },
  },

  { "akinsho/toggleterm.nvim", version = "*" },

  "stevearc/overseer.nvim",

  "mfussenegger/nvim-dap",
  "rcarriga/nvim-dap-ui",
  "nvim-neotest/nvim-nio",
  "jedrzejboczar/nvim-dap-cortex-debug",

  "lewis6991/gitsigns.nvim",

  {
    "nvim-lualine/lualine.nvim",
    dependencies = { "nvim-tree/nvim-web-devicons" },
  },

})

-- Mason bin in PATH for vim.lsp to find clangd
vim.env.PATH = vim.fn.stdpath("data") .. "/mason/bin:" .. vim.env.PATH

-- Mason
require("mason").setup()
require("mason-lspconfig").setup()

-- Clangd LSP (native NeoVIM 0.11 API)
vim.lsp.config("clangd", {
  cmd = {
    "clangd",
    "--background-index",
    "--clang-tidy",
    "--query-driver=/usr/bin/arm-none-eabi-*",
    "--header-insertion=iwyu",
  },
  filetypes = { "c", "cpp", "h" },
  root_markers = { "compile_commands.json", "Makefile", ".git" },
})
vim.lsp.enable("clangd")

-- LSP keymaps
vim.api.nvim_create_autocmd("LspAttach", {
  callback = function(args)
    local opts = { buffer = args.buf }
    vim.keymap.set("n", "gd",       vim.lsp.buf.definition,     opts)
    vim.keymap.set("n", "gD",       vim.lsp.buf.declaration,    opts)
    vim.keymap.set("n", "gr",       vim.lsp.buf.references,     opts)
    vim.keymap.set("n", "gi",       vim.lsp.buf.implementation, opts)
    vim.keymap.set("n", "K",        vim.lsp.buf.hover,          opts)
    vim.keymap.set("n", "<leader>rn", vim.lsp.buf.rename,       opts)
    vim.keymap.set("n", "<leader>ca", vim.lsp.buf.code_action,  opts)
  end,
})

-- Completion
local cmp = require("cmp")
cmp.setup({
  mapping = cmp.mapping.preset.insert({
    ["<C-Space>"] = cmp.mapping.complete(),
    ["<CR>"]      = cmp.mapping.confirm({ select = true }),
    ["<Tab>"]     = cmp.mapping.select_next_item(),
    ["<S-Tab>"]   = cmp.mapping.select_prev_item(),
  }),
  sources = {
    { name = "nvim_lsp" },
    { name = "luasnip" },
    { name = "path" },
  },
  snippet = {
    expand = function(args)
      require("luasnip").lsp_expand(args.body)
    end,
  },
})

-- Neo-tree
require("neo-tree").setup({
  window = { width = 30 },
  filesystem = {
    filtered_items = {
      hide_dotfiles = false,
      hide_gitignored = false,
    },
  },
})
vim.keymap.set("n", "<leader>e", ":Neotree toggle<CR>", { desc = "Toggle file tree" })

-- Telescope
require("telescope").setup()
vim.keymap.set("n", "<leader>ff", require("telescope.builtin").find_files,            { desc = "Find files" })
vim.keymap.set("n", "<leader>fg", require("telescope.builtin").live_grep,             { desc = "Live grep" })
vim.keymap.set("n", "<leader>fb", require("telescope.builtin").buffers,               { desc = "Find buffers" })
vim.keymap.set("n", "<leader>fs", require("telescope.builtin").lsp_document_symbols,  { desc = "LSP symbols" })

-- Toggleterm
require("toggleterm").setup({ shade_terminals = false })

local Terminal  = require("toggleterm.terminal").Terminal
local serial_term = Terminal:new({
  cmd           = "picocom -b 115200 /dev/ttyACM0",
  direction     = "vertical",
  count         = 3,
  close_on_exit = false,
})
vim.keymap.set("n", "<leader>ts", function() serial_term:toggle() end, { desc = "Terminal: serial" })

-- Overseer
require("overseer").setup({
  task_list = {
    direction = "bottom",
    min_height = 15,
  },
})

local overseer = require("overseer")

vim.keymap.set("n", "<leader>tb", function()
  overseer.run_template({
    name   = "make",
    params = { args = "-j" .. vim.fn.system("nproc"):gsub("\n", "") },
  }, function(task)
    if task then overseer.open({ enter = false }) end
  end)
end, { desc = "Build: make" })

vim.keymap.set("n", "<leader>tf", function()
  overseer.new_task({
    name = "Flash firmware",
    cmd  = "make",
    args = { "flash" },
    components = {
      { "on_output_quickfix", open = true },
      { "on_exit_set_status" },
      { "on_complete_notify" },
      "default",
    },
  }):start()
  overseer.open({ enter = false })
end, { desc = "Flash: st-flash" })

vim.keymap.set("n", "<leader>or", ":OverseerRun<CR>",    { desc = "Overseer: run task" })
vim.keymap.set("n", "<leader>ot", ":OverseerToggle<CR>", { desc = "Overseer: toggle" })

-- DAP + DAP-UI
local dap   = require("dap")
local dapui = require("dapui")

dapui.setup()

dap.listeners.after.event_initialized["dapui_config"]  = function() dapui.open()  end
dap.listeners.before.event_terminated["dapui_config"]  = function() dapui.close() end
dap.listeners.before.event_exited["dapui_config"]      = function() dapui.close() end

vim.keymap.set("n", "<F5>",         dap.continue,             { desc = "DAP: continue" })
vim.keymap.set("n", "<F10>",        dap.step_over,            { desc = "DAP: step over" })
vim.keymap.set("n", "<F11>",        dap.step_into,            { desc = "DAP: step into" })
vim.keymap.set("n", "<F12>",        dap.step_out,             { desc = "DAP: step out" })
vim.keymap.set("n", "<leader>db",   dap.toggle_breakpoint,    { desc = "DAP: toggle breakpoint" })
vim.keymap.set("n", "<leader>dr",   dap.repl.open,            { desc = "DAP: open REPL" })
vim.keymap.set("n", "<leader>du",   dapui.toggle,             { desc = "DAP: toggle UI" })

-- cortex-debug configuration for STM32F103 + ST-Link V2
require("dap-cortex-debug").setup({})

dap.configurations.c = {
  {
    name            = "STM32F103 Debug (OpenOCD)",
    type            = "cortex-debug",
    request         = "launch",
    servertype      = "openocd",
    executable      = "${workspaceFolder}/blink.elf",
    configFiles     = {
      "interface/stlink.cfg",
      "target/stm32f1x.cfg",
    },
    toolchainPrefix = "arm-none-eabi",
    gdbPath         = "/usr/bin/gdb-multiarch",
    runToEntryPoint = "main",
  },
}

-- Gitsigns
require("gitsigns").setup()

-- Lualine
require("lualine").setup({
  options = { theme = "auto" },
  sections = {
    lualine_a = { "mode" },
    lualine_b = { "branch", "diagnostics" },
    lualine_c = { "filename" },
    lualine_x = { "filetype" },
    lualine_y = { "progress" },
    lualine_z = { "location" },
  },
})
```

---

### 2.6 Mason and clangd

Launch NeoVIM and install clangd through Mason:
```
:MasonInstall clangd
```

Install cortex-debug adapter (requires Node.js — see Section 2.7):
```
:MasonInstall cortex-debug
```

Verify clangd is reachable:
```bash
~/.local/share/nvim/mason/bin/clangd --version
```

---

### 2.7 Node.js and npm

Required for the cortex-debug DAP adapter. Install from apt:
```bash
sudo apt install nodejs npm
node --version
npm --version
```

> Security note: npm packages for this workflow are installed exclusively through
> Mason, which pins versions and verifies checksums. Never run npm install -g
> for arbitrary packages outside of Mason's control. The cortex-debug adapter
> runs locally and makes no network calls during a debug session.

---

### 2.8 STM32CubeMX

CubeMX requires Java 21. Install it first:
```bash
sudo apt install openjdk-21-jre
```

Download the Linux installer from ST's website (free myST account required):
`st.com → Tools & Software → STM32CubeMX`

Make the installer executable and run it:
```bash
chmod +x SetupSTM32CubeMX-*.linux
./SetupSTM32CubeMX-*.linux
```

If the installer cannot find Java, create a symlink in the same directory:
```bash
# Find Java 21 location
dirname $(readlink -f $(which java))

# Create symlink (substitute actual path from above)
ln -s /usr/lib/jvm/java-21-openjdk-amd64 ~/Downloads/stm32cubemx-installer-dir/jre
```

CubeMX installs to `~/STM32CubeMX` by default. Launch it with:
```bash
~/STM32CubeMX/STM32CubeMX
```

On first launch, allow CubeMX to download the firmware package for your STM32 family
(F0, F1, F4, etc.) — this installs HAL and CMSIS headers locally.

---

### 2.9 ST-Link udev Rules

Without udev rules, flashing requires sudo. Fix this once:
```bash
# stlink-tools installs rules automatically on apt install
# If flashing still requires sudo, reload rules:
sudo udevadm control --reload-rules
sudo udevadm trigger
# Then unplug and replug the ST-Link dongle
```

Add your user to the dialout group for serial port access:
```bash
sudo usermod -aG dialout $USER
# Log out and back in for this to take effect
```

---

### 2.10 Verifying the Full Chain

Run these checks in order after a fresh install:

```bash
# 1. Compiler
arm-none-eabi-gcc --version

# 2. Debugger
arm-none-eabi-gdb --version

# 3. Flasher
st-flash --version

# 4. OpenOCD
openocd --version

# 5. ST-Link detection (with dongle plugged in)
st-info --probe

# 6. compiledb
compiledb --version

# 7. NeoVIM
nvim --version

# 8. Node
node --version
```

All eight should return version information without errors. If ST-Link detection
fails, check the udev rules and USB cable before debugging further.

---

*Last updated during initial environment setup session.*
*Configuration backed up to private Gitea instance.*
