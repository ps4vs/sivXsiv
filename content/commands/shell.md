# Shell Commands

## Navigation

```bash
# Change directory
cd <path>
cd ~       # home directory
cd -       # previous directory

# List files
ls -la     # detailed list with hidden files
ls -lh     # human-readable sizes

# Current path
pwd
```

## File Operations

```bash
# Copy
cp <source> <dest>
cp -r <source> <dest>  # recursive (for directories)

# Move/Rename
mv <source> <dest>

# Delete
rm <file>
rm -rf <directory>  # recursive force (be careful!)

# Create directory
mkdir <name>
mkdir -p path/to/nested/dir
```

## Search & Text

```bash
# Find files
find . -name "*.txt"

# Search in files
grep -r "search term" .

# Count lines
wc -l <file>

# View file
cat <file>
less <file>  # scrollable
head <file>  # first 10 lines
tail <file>  # last 10 lines
```

## Process Management

```bash
# List processes
ps aux
ps aux | grep <name>

# Kill process
kill <PID>
kill -9 <PID>  # force kill

# Background job
<command> &

# Jobs list
jobs
```

## Common Workflows

Add your own workflows here...