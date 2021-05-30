- Install terser locally or globally `npm i terser`
- Open IDEA **Settings/Preferences** (`CTRL+ALT+S`)
- click **File Watchers** under **Tools**
- Click `+` Select `Custom`
![Add Custom Template](https://i.ibb.co/024Dzwh/Screenshot-1.png)
- - Program: select path `terser` bin OR type `terser` only if you installed terser globally
- - Arguments: `$FileDir$\$FileName$ -o $FileDir$\$FileNameWithoutExtension$.min.js -c -m --ie8`
- - - change `\` to `/` if you using LINUX
- - - change parameter terser from `-c` - `ie8` as you want do
- - Output Path To Refresh: `$FileNameWithoutExtension$.min.js`
- See Screenshot For Configuration
![Configuration 1](https://i.ibb.co/0YRZNj7/Screenshot-2.png)
![Detailed Arguments](https://i.ibb.co/TtHPZJg/Screenshot-3.png)

[Source](https://www.webmanajemen.com/2021/05/compress-es6-on-intellij-idea.html)