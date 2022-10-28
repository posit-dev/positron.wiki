Presuming you already have a working R and Positron dev environment, here's how to connect the two.

### Build Amalthea and Ark

Install Rust using [rustup](https://rustup.rs/) if you don't already have a Rust toolchain. Then, enter the `positron/amalthea` directory and run this command:

```shell
% cargo build
```

### Set up the extension

Next, open Positron and tell it where the kernel lives. Open the Settings UI, and search for `ark`. Set the `Kernel > Path` value to the absolute path to the kernel you built. It will be in `positron/amalthea/target/debug/ark`. 

<img width="701" alt="image" src="https://user-images.githubusercontent.com/470418/197307289-a73d5f29-2c1c-4d2c-ac2c-d9c643d47e90.png">

Alternately, you can use the `ARK: Set Kernel Path` command and point at the above folder.

**Close and reopen Positron** for the setting to take effect.

### Select the Language Runtime

Next, from the Command Palette, run the *Select Active Language Runtime* command. It will display a menu; choose "ARK" from the menu and press Enter.

### Bam.

You're in business. Go to the _Console_ tab and run the "Create New REPL" command if you want to start interacting with R.

