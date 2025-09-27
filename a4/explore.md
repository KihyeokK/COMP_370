Questions and answers:
- How big is the dataset?
    - 36860 lines. Can be obtained with `wc -l clean_dialog.csv` command. Can use `ls -l clean_dialog.csv` command to obtain size in bytes too.
- What’s the structure of the data? (i.e., what are the field and what are values in them)
    - It's comma separate values. Fields are title, writer, pony, and dialog. Can be checked with `cat clean_dialog.csv`.
- How many episodes does it cover?
    - 196 Episodes.
    - Instead of using csvtool, I used awk, sort and wc, to get the episodes, then count. `awk -F',' '{print $1}' clean_dialog.csv | sort -u | wc -l`. This should output 197, but since we checked with cat that first line is header, it should be 196 episodes.
- During the exploration phase, find at least one aspect of the dataset that is unexpected – meaning that it seems like it could create issues for later analysis:
    - There are some lines with multiple pony names. Like `Narrator and Twilight Sparkle`.