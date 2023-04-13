This guide quickly illustrates how to create a Folder Action in macOS Automator.

1. You will need to create a new Folder Action in Automator and attach it to the desired directory (example uses the Downloads folder)
2. Add a "Run Shell Script" module to the Automator, add the following code:

```bash
source /Users/<username>/.zshrc
for f in "$@"
do
	if [[ "$f" == *"secure-email"* ]]; then
		/opt/homebrew/bin/seppmail-converter -q -o -d "$f"
	fi
done
```

3. Add a "Reveal Finder Items" directly after the "Run Shell Script" command. This will reveal the generated items in a finder window.

<img width="718" alt="Screenshot 2023-04-13 at 23 06 36" src="https://user-images.githubusercontent.com/19863638/231882895-dccb1c36-348c-4ccb-a0b1-8670140a1497.png">
