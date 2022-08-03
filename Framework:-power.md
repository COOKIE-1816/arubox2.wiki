# Power off
`powf()` method (as **pow**er of**f**) can be used to power off the computer. 

# Machine reset
`rst()` method (as **r**e**s**e**t**) can be used to reset the machine. This is actually powering off the machine and then powering it back on. But `rst` has a `kpmem` boolean argument which can be used to keep all memory bits at the current state. Use `rst(true)` to keep the memory.