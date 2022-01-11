部分软件会删除 uBlock Origin ("uBO")，原因尚不清楚，也许是 uBO 的扩展包包含了恶意软件规则列表 -- 我这么做是希望 uBO 安装后不必先下载就能使用所有的过滤规则（后台更新是自动完成的，最终规则列表也会在后台自动更新）。

下面是一些已知会卸载 uBlock Origin 的软件：

- Avira AntiVirus：
    - https://github.com/gorhill/uBlock/issues/882
    - https://github.com/gorhill/uBlock/issues/1074

    报告形式：https://analysis.avira.com/en/submit

- ClamAV (optionally with Immunet/Malware Patrol)：
    - https://github.com/gorhill/uBlock/issues/2315    
    - https://github.com/uBlockOrigin/uBlock-issues/issues/599
    - https://github.com/uBlockOrigin/uBlock-issues/issues/698
    - https://github.com/uBlockOrigin/uBlock-issues/issues/700

    报告形式：
    - ClamAV：https://www.clamav.net/reports/fp
    - Immunet：https://www.immunet.com/false_positive
    - Malware Patrol：`fp (@) malwarepatrol.net`

- Junkware Removal Tool：
    - https://github.com/gorhill/uBlock/issues/882#issuecomment-154879542

    支持论坛：https://forums.malwarebytes.com/forum/122-false-positives/

    注意：[The Junkware Removal Tool has been discontinued by it's creator](https://forums.malwarebytes.com/topic/213402-junkware-removal-tool-to-be-discontinued/) - Malwarebytes - 因此很可能无法解决假阳性问题

- SpyHunter 4：
    - https://github.com/gorhill/uBlock/issues/1009
    - [有兴趣的可以看看](http://www.bleepingcomputer.com/forums/t/550005/spyhunter-vs-malwarebytes-vs-iobit/#entry3491488): "In _my opinion_ SpyHunter is a **dubious program** with a high rate of [false positives](https://www.mywot.com/en/scorecard/enigmasoftware.com)"。