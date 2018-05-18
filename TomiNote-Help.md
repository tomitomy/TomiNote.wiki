
TomiNote Help



[ --- Note --- ]



This program only supports characters in the range of "Unicode UCS-2" (0000 ~ FFFF). If there are characters beyond this range in your database, the function of "History" and "Search or Replace" will be abnormal.



The database engine used by this program is SQLite3, you need to install SQLite3 in order to use this program normally, or you can put the SQLite3 dynamic link library file (sqlite3.dll in Windows or libsqlite3.so in Linux) into the "lib" directory of the program's directory.



All configuration information for this program is saved in the ".ini" file with the same name as the program, you can delete the configuration file to make the program restore the default settings, configuration file is in the 'config' directory of the program's directory.



This program uses dynamic load node, when you open a database, it will not load all the nodes, only the first depth nodes will be loaded, when you expand a node, its child nodes will be loaded, so you don't have to worry about loading too much data too slow, but the count of nodes should not exceed 2147483640, which is determined by the type of integer used in the program, you can modify the source code to make it support more the number of nodes, but also consume more database space.



You can use the command line parameter --c or --config to specify the directory of the configuration file, such as: TomiNote --config=~/.config/TomiNote



You can use the command line parameter --l or --lang to specify the directory of the language files, such as: TomiNote --lang=/usr/share/TomiNote/languages







[ --- Move And Copy Node --- ]



You can use Move Up or Move Down functions to move the selected node, if you move up the first node, the node will be moved to the end, if you move down the last node, the node will be moved to the head.



You can use Move Left or Move Right to move the selected node, then the node looks like it is moved left or right. Note that if the node is in the Expanded state, then after the Move Right, all its child nodes will be moved to behind itself. If the node is in the Collapsed state, its child nodes will remain (this is more in line with what you would like to see).



You can also drag and drop the node as follows:







Move To Target Front:

Clrl + Shift + Drag -> Release Mouse Button -> Release Ctrl and Shift Key



Move To Target Behind:

Ctrl + Drag -> Release Mouse Button -> Release Ctrl Key



Move To Target First Child:

Clrl + Shift + Drag -> Release Ctrl and Shift Key -> Release Mouse Button



Move To Target Last Child:

Clrl + Drag -> Release Ctrl Key -> Release Mouse Button







Copy To Target Front:

Alt + Shift + Drag -> Release Mouse Button -> Release Alt and Shift Key



Copy To Target Behind:

Alt + Drag -> Release Mouse Button -> Release Alt Key



Copy To Target First Child:

Alt + Shift + Drag -> Release Alt and Shift Key -> Release Mouse Button



Copy To Target Last Child:

Alt + Drag -> Release Alt Key -> Release Mouse Button







Drag and Drop has a feature: if you only use the Ctrl or Alt keys to drag and drop (without the Shift key), then if you are dragging forward, you can drag the node to the front of the target, if you are dragging backward, you can drag the node to the behind of the target. E.g:







Move To Target Front:

Ctrl + Drag(Move Forward) -> Release Mouse Button -> Release Ctrl Key



Move To Target Behind:

Ctrl + Drag(Move Backward) -> Release Mouse Button -> Release Ctrl Key







Copy To Target Front:

Alt + Drag(Move Forward) -> Release Mouse Button -> Release Alt Key



Copy To Target Behind:

Alt + Drag(Move Backward) -> Release Mouse Button -> Release Alt Key







You can drag node from the Directory Tree and drop into the Recycler, or drag from the Recycler and drop into the Directory Tree.



Note: If your system does not support "Alt + drag" operation, you can use "Ctrl + Alt + drag" to copy the node.







[ --- Recent Files --- ]



The recent files will listed in the File menu. The menu order in this list will not change, to facilitate you to quickly find the last opened file. If you open more than 10 files, the oldest opened file item will be removed from the list. If you want to remove a recent file item, you can hold down the Shift key and then click the recent file item.



All Drop-Down Lists in this program are supports press the Shift key to delete item also. such as "recent search string list" or "recent replace string list".







[ --- Save And Backup --- ]



The Auto Save Timer will start after opening the file, and will reset after saving the file.



You can change the Auto Save Timer interval in the Options dialog box. If set to 0, Auto Save is disabled.



The Auto Save function checks the remaining time every minute, and if the remaining time is 0, Auto Save is performed and the remaining time is reset.







The Auto Backup Timer will start after the first time save the file. If you never saved the file after last backup, the Auto Backup Timer will not start.



You can change the Auto Backup Timer interval in the Options dialog box. If set to 0, Auto Backup is disabled.



You can change the maximum count of Auto Backup files in the Options dialog box. If set to 0, Auto Backup is disabled.



The Auto Backup function checks the remaining time every minute, and if the remaining time is 0, Auto Backup is performed and the remaining time is reset.



When you close the database, the remaining time of Auto Backup will store to the database.



You can see the remaining time for Auto Save and Auto Backup in the Status Bar.







[ --- History Record --- ]



This program will keep the History of all nodes, including the history of all Replace and Script operations, you can Undo or Redo any node at any time.



When you Undo or Redo through the Toolbar button, the changes in the note will be selected so that you can know what is changed. If you Undo or Redo via a shortcut, nothing will be selected.



You can limit the maximum capacity and minimum count of single node's history in the Options dialog box. If you set it to 0, there is no limit. the history will give priority to the Minimum Count limit, and secondly will consider the Maximum Capacity limit.



You can discard the history to free up memory. You can do this in the Options dialog box.







[ --- Search And Replace --- ]



You can search for text in Node Name and Node Content. You can search for text in Selected Node or Selected Branch or Whole Tree.



In the Search dialog box, after entering Search String or Replace String, you can also perform Search or Replace operation with "Ctrl + Enter".



The Search Results or Replace Results are listed in the Information Bar. You can double-click the entry in the Information Bar to jump to the corresponding location of the search results, or browse the search results in turn by using the F3 or F4 key.



The maximum number of search results is limited to 50000 because too many search results will cause the Information Bar load slowly. You can modify this value in the Options dialog box. If it is set to 0, there is no limit.



Search and Replace are performed in a separate thread, and you can abort the Search or Replace process at any time by clicking the Stop button in the Toolbar.







The Carriage Return Character and the NewLine Character in Search Box and Replace Box will be converted to \nr \\n, the Tab Character will be converted to \\t, the Backslash Character will not be processed, only "the separate backslash in front of special character" will be converted to \\\\. For example:



'\\a\\\\'#10 will be converted to '\\a\\\\\\n' (the double backslash in front of special character #10 will be ignored),



'\\a\\'#10 will be converted to'\\a\\\\\\n' (the separate backslash in front of special character #10 will be converted).



If you perform a Search or Replace operation, the "\\r \\n \\t \\\\ \\xFF" in the Search String or Replace String will be converted to "Carriage Return, NewLine, Tab, Backslash, and Ascii Character Char($FF)". \\x will not be converted if the two characters after \\x are not hexadecimal characters.







The Name Filter option in the Search dialog box is used to specify the name of the node to be filtered. The filter condition uses regular expression syntax. Only nodes whose name matches the filter condition perform Search or Replace operations.







Note: The Search and Replace operations are taken the content from the database to process, and the Line-Ending used in the database is \\n, so you can never find the \\r character.



Note: If the pasted content contains Line-Ending character that do not match the current system, you can convert the Line-Ending to the current system's Line-Ending by "switching to other node and then switching back". The wrong Line-Ending will cause the search result to display incorrectly.







[ --- Import And Export --- ]



You can import data from the Text File or Directory or Database File to the current database, you can also export the Node or the Branch or the Whole Tree in the current database to Text File or Directory or Database File.



The "Export To Database" function will compress the fragmented space in the database.



If you export the data to an existing database file, the original data in the target file will not be overwritten, and the new data will be append to the end of the target file.



Note: The files to be imported only supports the text file of the UTF8 format.



Note: The Save As operation is implemented using the "Export To Database" function. The Save As operation will delete the target file first, without retaining the data in the target file.



Note: The Backup function is implemented using the "Export To Database" function, the Backup funciton will backup the nodes in the Directory Tree and Recycler.







[ --- Utils --- ]



The Sort tool can sort sibling nodes or subnodes.







The Split tool can split one note into multiple subnodes.



In the Split tool, the Separator String is the symbol that used to split the note, its using the regular expression syntax, the program will search for the Sparator String in the note, then split the text before and after the Separator String into two parts, then save them to the different child nodes. the Title String is also use the regular expression syntax, the program will search the Title String in the splitted text, then the Title String will be used as the name of the child node. If the Include Separator option is checked, the Separator String will be include in the splitted text, otherwise it will not be include. If the "Add Prefix Number" option is checked, a serial number will be added to the beginning of the subnode name, the length of the number is specified in the edit box which follow the option.







The Rename tool can search for a string in the node name or the note, then replace it with the specified string, and then rename the node using the replaced result.



In the Rename tool, the Search String and Replace String must use regular expression. The Rename operation will be applied to the current node and its descendant nodes, if a node's search result is empty, it will be ignored, it will not be renamed. If you checked the "Only affect at specified depth" option, only nodes with a specified depth will be renamed, and nodes not belonging to this depth will be ignored.







The Script tool can perform Multi-Replace on multiple nodes. You can edit the script in the Script tool, or you can use the Main Program to open the script database directly for editing. The script database is placed in the "config" directory and the file name is "script.tdb".



The Name Filter option in the Script tool is used to specify the node name to be filtered. The filter condition uses regular expression syntax. Only nodes whose names match the filter condition execute the Script.



You can see the Script menu in the popup menu of the Note Editor, which lists all the script names. You can use it to perform script operations on the Current Note or on the Selected Text.







The content of the script is very simple, it is the duplication of two lines: one line is the search for content, one line is the replace content, the search for content must begin with "srch=", and the replace content must begin with "repl=", such two lines can be repeated multiple times, for example:



----------

srch=Dad

repl=Son



srch=Mom

repl=Daughter

----------



This script will replace all "Dad" with "Son", and replace all "Mom" with "Daughter".







You can use "case=True" to specify CaseSensitive or "case=False" to specify CaseInSensitive, for example:



----------

case=True



srch=Dad

repl=Son



case=False



srch=Mom

repl=Daughter

----------



case=True is the default setting.







In addition, you can use "mode=" to specify the search rule, there are 3 rules to chiose:



mode=General

mode=RegExpr

mode=OneToOne



the General mode is the default mode, which is an ordinary search and replace function.



The RegExpr mode is used like this:



The RegExpr mode is to use Regular Expression to search and replace, usage is as follows:



----------

mode=RegExpr



srch=([a-zA-Z])([0-9])

repl=$1 $2



srch=([0-9])([a-zA-Z])

repl=$1 $2

----------



This script will add a Space Character between all letters and numbers.



The OneToOne mode is a one-to-one general search and replace, usage is as follows:



----------

mode=OneToOne

case=False



srch=Dad|Mom|Cat|Chicken

repl=Son|Daughter|Dog|Duck

----------



This script will replace "Dad" with "Son", replace "Mom" with "Daughter", replace "Cat" with "Dog", replace "Chicken" with "Duck". This mode can't use regular expression. If you want to search for "|", you can use \\x7C to search it.







In addition, you can use "loop=" to specify the number of loop for some replace operation, for example:



----------

mode=RegExpr



loop=9999

srch=“([^“”]*)“

repl=“$1”



srch=”([^“”]*)”

repl=”$1“

loop=End

----------



This script will execute replace operation between "loop=9999" and "loop=End" many times, if the search from content is:



“AAA”,“BBB“,”CCC“,”DDD“



Then the script will replace it to:



“AAA”,“BBB”,“CCC”,“DDD”



This script will not loop 9999 times, if no matches are found in a loop, the loop will be aborted. If there is no scripts after "loop=End", the "loop=End" can be omitted. you can also use "loop=" like this (there are 2 loops, one is from the first "loop=9999" to the second "loop=9999", another is from the second "loop=9999" to the end):



----------

mode=RegExpr



loop=9999

srch=“([^“”]*)“

repl=“$1”



srch=”([^“”]*)”

repl=”$1“



loop=9999

srch=‘([^‘’]*)‘

repl=‘$1’



srch=’([^‘’]*)’

repl=’$1‘

----------



Every time a "loop=n" (n>0) is encountered, the previous loop will start executing.







[ --- Others --- ]



You can set the font name and font size in the Options dialog box, if the font name set is empty, the system default font name is used, if the font size is set to 0, the system default font size is used.



You can also use "Ctrl + MouseWheel" or "Ctrl + Shift + MouseWheel" to adjust the font size.



You can switch between bright theme and dark theme, and you can also customize the foreground and background colors for each theme.



When you perform a Collapse operation, if the current node has no children, its parent node is collapsed. If you hold down the Shift key, you can collapse to the Root Node.



In the case of the TreeBar is closed, you can use "Ctrl + PageUp" and "Ctrl + PageDown" to switch nodes for browsing.







[ --- Partial Shortcuts --- ]



Search                        : Ctrl + F

Prev Search Result            : F3

Next Search Result            : F4

Utils                         : Ctrl + G



Recycle node                  : Ctrl + Shift + Delete

Delete node                   : Alt + Shift + Delete



Select the previous node      : Ctrl + PageUp

Select the next node          : Ctrl + PageDown



Undo                          : Ctrl + Z

Redo                          : Ctrl + Shift + Z / Ctrl + Y



Toggle MenuBar                : F5

Toggle ToolBar                : F6

Toggle StatBar                : F7

Toggle TreeBar                : F9  /  Alt + 1

Toggle InfoBar                : F10 /  Alt + 2

Toggle RecyBar                : F8  /  Alt + 3



Toggle FullScreen             : F11

Toggle FullWindow             : F12



Toggle Theme                  : Ctrl + Q / Alt + 4



Help                          : F1 / Shift + F1







[ --- Language Files --- ]



You can put your own language file in the "languages" directory to localize the program. The language corresponding to each language file is as follows:



TomiNote.af.po    = Afrikaans

TomiNote.am.po    = Amharic

TomiNote.ar.po    = Arabic

TomiNote.ar_ae.po = Arabic(United Arab Emirates)

TomiNote.ar_bh.po = Arabic(Bahrain)

TomiNote.ar_dz.po = Arabic(Algeria)

TomiNote.ar_eg.po = Arabic(Egypt)

TomiNote.ar_iq.po = Arabic(Iraq)

TomiNote.ar_jo.po = Arabic(Jordan)

TomiNote.ar_kw.po = Arabic(Kuwait)

TomiNote.ar_lb.po = Arabic(Lebanon)

TomiNote.ar_ly.po = Arabic(Libya)

TomiNote.ar_ma.po = Arabic(Morocco)

TomiNote.ar_om.po = Arabic(Oman)

TomiNote.ar_qa.po = Arabic(Qatar)

TomiNote.ar_sa.po = Arabic(Saudi Arabia)

TomiNote.ar_sy.po = Arabic(Syria)

TomiNote.ar_tn.po = Arabic(Tunisia)

TomiNote.ar_ye.po = Arabic(Yemen)

TomiNote.as.po    = Assamese

TomiNote.az.po    = Azeri

TomiNote.az_az.po = Azeri(Cyrillic)

TomiNote.be.po    = Belarusian

TomiNote.bg.po    = Bulgarian

TomiNote.bn.po    = Bengali

TomiNote.bo.po    = Tibetan

TomiNote.bs.po    = Bosnian

TomiNote.ca.po    = Catalan

TomiNote.cs.po    = Czech

TomiNote.cy.po    = Welsh

TomiNote.da.po    = Danish

TomiNote.de.po    = German

TomiNote.de_at.po = German(Austria)

TomiNote.de_ch.po = German(Switzerland)

TomiNote.de_de.po = German(Germany)

TomiNote.de_li.po = German(Liechtenstein)

TomiNote.de_lu.po = German(Luxembourg)

TomiNote.dv.po    = Maldivian

TomiNote.el.po    = Greek

TomiNote.en.po    = English

TomiNote.en_au.po = English(Australia)

TomiNote.en_bz.po = English(Belize)

TomiNote.en_ca.po = English(Canada)

TomiNote.en_cb.po = English(Caribbean)

TomiNote.en_gb.po = English(Great Britain)

TomiNote.en_ie.po = English(Ireland)

TomiNote.en_in.po = English(India)

TomiNote.en_jm.po = English(Jamaica)

TomiNote.en_nz.po = English(New Zealand)

TomiNote.en_ph.po = English(Philippines)

TomiNote.en_tt.po = English(Trinidad)

TomiNote.en_us.po = English(United States)

TomiNote.en_za.po = English(Southern Africa)

TomiNote.es.po    = Spanish

TomiNote.es_ar.po = Spanish(Argentina)

TomiNote.es_bo.po = Spanish(Bolivia)

TomiNote.es_cl.po = Spanish(Chile)

TomiNote.es_co.po = Spanish(Colombia)

TomiNote.es_cr.po = Spanish(Costa Rica)

TomiNote.es_do.po = Spanish(Dominican Republic)

TomiNote.es_ec.po = Spanish(Ecuador)

TomiNote.es_es.po = Spanish(Traditional)

TomiNote.es_gt.po = Spanish(Guatemala)

TomiNote.es_hn.po = Spanish(Honduras)

TomiNote.es_mx.po = Spanish(Mexico)

TomiNote.es_ni.po = Spanish(Nicaragua)

TomiNote.es_pa.po = Spanish(Panama)

TomiNote.es_pe.po = Spanish(Peru)

TomiNote.es_pr.po = Spanish(Puerto Rico)

TomiNote.es_py.po = Spanish(Paraguay)

TomiNote.es_sv.po = Spanish(ElSalvador)

TomiNote.es_uy.po = Spanish(Uruguay)

TomiNote.es_ve.po = Spanish(Venezuela)

TomiNote.et.po    = Estonian

TomiNote.eu.po    = Basque

TomiNote.fa.po    = Farsi

TomiNote.fi.po    = Finnish

TomiNote.fo.po    = Faroese

TomiNote.fr.po    = French

TomiNote.fr_be.po = French(Belgium)

TomiNote.fr_ca.po = French(Canada)

TomiNote.fr_ch.po = French(Switzerland)

TomiNote.fr_fr.po = French(France)

TomiNote.fr_lu.po = French(Luxembourg)

TomiNote.ga.po    = Irish

TomiNote.gd.po    = Gaelic(Scotland)

TomiNote.gd_ie.po = Gaelic(Ireland)

TomiNote.gl.po    = Galician

TomiNote.gn.po    = Guarani(Paraguay)

TomiNote.gu.po    = Gujarati

TomiNote.he.po    = Hebrew

TomiNote.hi.po    = Hindi

TomiNote.hr.po    = Croatian

TomiNote.hu.po    = Hungarian

TomiNote.hy.po    = Armenian

TomiNote.id.po    = Indonesian

TomiNote.is.po    = Icelandic

TomiNote.it.po    = Italian

TomiNote.it_ch.po = Italian(Switzerland)

TomiNote.it_it.po = Italian(Italy)

TomiNote.ja.po    = Japanese

TomiNote.ka.po    = Georgian

TomiNote.kk.po    = Kazakh

TomiNote.km.po    = Khmer

TomiNote.kn.po    = Kannada

TomiNote.ko.po    = Korean

TomiNote.ks.po    = Kashmiri

TomiNote.la.po    = Latin

TomiNote.lo.po    = Lao

TomiNote.lt.po    = Lithuanian

TomiNote.lv.po    = Latvian

TomiNote.mi.po    = Maori

TomiNote.mk.po    = FYRO Macedonia

TomiNote.ml.po    = Malayalam

TomiNote.mn.po    = Mongolian

TomiNote.mr.po    = Marathi

TomiNote.ms.po    = Malay

TomiNote.ms_bn.po = Malay(Brunei)

TomiNote.ms_my.po = Malay(Malaysia)

TomiNote.mt.po    = Maltese

TomiNote.my.po    = Burmese

TomiNote.nb.po    = Norwegian(Bokml)

TomiNote.ne.po    = Nepali

TomiNote.nl.po    = Dutch

TomiNote.nl_be.po = Dutch(Belgium)

TomiNote.nl_nl.po = Dutch(Netherlands)

TomiNote.no.po    = Norwegian

TomiNote.or.po    = Oriya

TomiNote.pa.po    = Punjabi

TomiNote.pl.po    = Polish

TomiNote.pt.po    = Portuguese

TomiNote.pt_br.po = Portuguese(Brazil)

TomiNote.pt_pt.po = Portuguese(Portugal)

TomiNote.rm.po    = Raeto(Romance)

TomiNote.ro.po    = Romanian

TomiNote.ro_mo.po = Romanian(Moldova)

TomiNote.ru.po    = Russian

TomiNote.ru_mo.po = Russian(Moldova)

TomiNote.sa.po    = Sanskrit

TomiNote.sb.po    = Sorbian

TomiNote.sd.po    = Sindhi

TomiNote.si.po    = Sinhalese

TomiNote.sk.po    = Slovak

TomiNote.sl.po    = Slovenian

TomiNote.so.po    = Somali

TomiNote.sq.po    = Albanian

TomiNote.sr.po    = Serbian(Latin)

TomiNote.sr_sp.po = Serbian(Cyrillic)

TomiNote.sv.po    = Swedish

TomiNote.sv_fi.po = Swedish(Finland)

TomiNote.sv_se.po = Swedish(Sweden)

TomiNote.sw.po    = Swahili

TomiNote.sz.po    = Sami(lappish)

TomiNote.ta.po    = Tamil

TomiNote.te.po    = Telugu

TomiNote.tg.po    = Tajik

TomiNote.th.po    = Thai

TomiNote.tk.po    = Turkmen

TomiNote.tn.po    = Setswana

TomiNote.tr.po    = Turkish

TomiNote.ts.po    = Tsonga

TomiNote.tt.po    = Tatar

TomiNote.uk.po    = Ukrainian

TomiNote.ur.po    = Urdu

TomiNote.uz.po    = Uzbek(Latin)

TomiNote.uz_uz.po = Uzbek(Cyrillic)

TomiNote.ve.po    = Venda

TomiNote.vi.po    = Vietnamese

TomiNote.xh.po    = Xhosa

TomiNote.yi.po    = Yiddish

TomiNote.zh.po    = Chinese

TomiNote.zh_cn.po = Chinese(China)

TomiNote.zh_hk.po = Chinese(Hong Kong SAR)

TomiNote.zh_mo.po = Chinese(Macau SAR)

TomiNote.zh_sg.po = Chinese(Singapore)

TomiNote.zh_tw.po = Chinese(Taiwan)

TomiNote.zu.po    = Zulu





　



　



　



[ --- 注意 --- ]



本程序仅支持“Unicode UCS-2”范围内的字符（0000～FFFF）。如果你的数据库中存在超出该范围的字符，则“历史记录”和“搜索替换”功能将出现异常。



本程序使用 SQLite3 作为数据库引擎，你需要安装 SQLite3 才能正常使用本程序，或者你也可以把 SQLite3 的动态链接库文件（在 Windows 中是 sqlite3.dll，在 Linux 中是 libsqlite3.so）放到本程序所在目录中的“lib”目录中即可。



本程序的所有配置信息都存放在与本程序同名的“.ini”文件中，你可以删除配置文件以恢复程序的默认设置。配置文件存放在 config 目录中。



本程序使用动态载入节点的方式，当打开数据库时，并不会载入所有节点，只会载入第一层节点，当你展开某个节点时，才会载入它的下一级节点，所以你不必担心数据太多造成加载太慢，但是你的节点数量不应该超过 2147483640 个，这是本程序所使用的整数类型所决定的，你可以修改本程序的源代码使它支持更多的节点数量，但同时也会占用更多的数据库空间。需要注意的是，当你使用“替换功能”或“脚本功能”的时候，所有被搜索到的节点都会被自动加载，因为要处理它们的历史记录信息。



你可以使用命令行参数 --c 或 --config 来指定配置文件的存放目录，例如：--config=~/.config/TomiNote



你可以使用命令行参数 --l 或 --lang 来指定语言文件的存放目录，例如：--lang=/usr/share/TomiNote/languages







[ --- 移动和复制节点 --- ]



你可以使用“上移”或“下移”功能来移动选定的节点，如果你上移第一个节点，则该节点会被移到最后，如果你下移最后一个节点，则该节点会被移到最前。



你也可以使用“左移”或“右移”功能来移动节点，节点看起来就像被左移或右移一样，需要注意的是，如果即将“右移”的节点处于“展开”状态，那么右移之后，它的所有子节点将被移到自身之后，如果处于“收起”状态，则它的子节点将保持不变（这样更符合你希望看到的样子）。



你还可以拖拽节点，方法如下：







移动到目标之前：

Clrl + Shift + 拖拽 -> 释放鼠标按键 -> 释放 Ctrl 和 Shift 键



移动到目标之后：

Ctrl + 拖拽 -> 释放鼠标按键 -> 释放 Ctrl 键



移动到目标子节点最前：

Clrl + Shift + 拖拽 -> 释放 Ctrl 和 Shift 键 -> 释放鼠标按键



移动到目标子节点最后：

Clrl + 拖拽 -> 释放 Ctrl 键 -> 释放鼠标按键







复制到目标之前：

Alt + Shift + 拖拽 -> 释放鼠标按键 -> 释放 Alt 和 Shift 键



复制到目标之后：

Alt + 拖拽 -> 释放鼠标按键 -> 释放 Alt 键



复制到目标子节点最前：

Alt + Shift + 拖拽 -> 释放 Alt 和 Shift 键 -> 释放鼠标按键



复制到目标子节点最后：

Alt + 拖拽 -> 释放 Alt 键 -> 释放鼠标按键







拖拽操作有一个特性，如果你只使用 Ctrl 或 Alt 键进行拖拽（没有使用 Shift 键），那么如果你是向前拖拽，则可以将节点拖拽到目标之前，如果是向后拖拽，则可以将节点拖拽到目标之后。例如：







移动到目标之前：

Ctrl + 拖拽（向前移动） -> 释放鼠标按键 -> 释放 Ctrl 键



移动到目标之后：

Ctrl + 拖拽（向后移动） -> 释放鼠标按键 -> 释放 Ctrl 键







复制到目标节点之前：

Alt + 拖拽（向前移动） -> 释放鼠标按键 -> 释放 Alt 键



复制到目标节点之后：

Alt + 拖拽（向后移动） -> 释放鼠标按键 -> 释放 Alt 键







你可以从目录树拖拽节点到回收站，也可以从回收站拖拽节点到目录树。



注意：如果你的系统不支持“Alt + 拖拽”操作，你可以使用“Ctrl + Alt + 拖拽”实现节点的复制。







[ --- 最近打开的文件 --- ]



在“文件”菜单中会列出“最近打开的文件”，该列表中的菜单顺序不会发生改变，方便你快速找到上次打开的文件，如果你打开的文件数量超过 10 个，则最早打开的文件项将被移除。如果你想删除某个文件项，可按住 Shift 键不放，然后点击该文件项即可。



本程序中的所有“下拉列表”都支持通过 Shift 键删除项目，比如“最近搜索的字符串列表”，“最近替换的字符串列表”。







[ --- 保存和备份 --- ]



“自动保存”计时器会在打开文件时启动，会在保存文件时自动复位。



你可以在“选项”对话框中修改“自动保存”的时间间隔，如果设置为 0，则“自动保存”功能将被禁用。



“自动保存”功能会每分钟检查一次剩余时间，如果剩余时间为 0，则执行“自动保存”，并将剩余时间复位。







“自动备份”计时器会在第一次保存文件时启动，如果你在上次备份之后从未保存过文件，则“自动备份”计时器将不会启动。



你可以在“选项”对话框中修改“自动备份”的时间间隔，如果设置为 0，则“自动备份”功能将被禁用。



你可以在“选项”对话框中修改“自动备份”的文件总数，如果设置为 0，则“自动备份”功能将被禁用。



“自动备份”功能会每分钟检查一次剩余时间，如果剩余时间为 0，则执行“自动备份”，并将剩余时间复位。



关闭数据库时，“自动备份”的剩余时间将被存储到数据库中。



你可以在“状态栏”中看到“自动保存”和“自动备份”的剩余时间。







[ --- 历史记录 --- ]



本程序会保留所有节点的“历史记录”，包括所有“替换”和“脚本”操作的“历史记录”都会被保留，你可以随时对任何节点进行“撤销”或“恢复”操作。



当你通过“工具栏”按钮进行“撤销”或“恢复”操作时，笔记中的改动部分将会被选中，方便你知道撤销或恢复了什么内容。如果你通过快捷键执行“撤销”或“恢复”操作，则不会选中这些内容。



你可以在“选项”对话框中限制单个节点的“历史记录最大容量”和“历史记录最少数量”，如果设置为 0，则表示没有限制。历史记录会优先保证“最少数量”限制，其次才会考虑“最大容量”限制。



你可以丢弃历史记录以便释放内存，你可以在“选项”对话框中执行该操作。







[ --- 搜索和替换 --- ]



你可以在“节点名称”和“节点内容”中搜索或替换文本。你可在“所选节点”或“所选分支”或“所有节点”中搜索或替换文本。



在“搜索”对话框中，输入“搜索内容”或“替换内容”后，也可以通过“Ctrl + 回车”来执行“搜索”或“替换”操作。



“搜索”或“替换”结果将在“信息栏”列出，你可以双击“信息栏”中的条目以跳转到搜索结果所对应的位置，或者通过 F3 或 F4 键来依次浏览搜索结果。



搜索结果的最大数量限制为 50000，因为太多的搜索结果会导致“信息栏”加载缓慢。你可以在“选项”对话框中修改这个值，如果设置为 0 则表示没有限制。



“搜索”和“替换”是在一个“单独的线程”中执行的，你可以通过点击“工具栏”中的“停止”按钮随时中止“搜索”或“替换”过程。







“搜索框”和“替换框”中的“回车符”和“换行符”将被转换为 \r 和 \n，“制表符”将被转换为 \t，“反斜线”不会被处理，只有“特殊字符前面的单独反斜线”会被转换为 \\。例如：



'\a\\'#10 会被转换为 '\a\\\n'（特殊字符 #10 前面的双反斜线会被忽略）



'\a\'#10 会被转换为 '\a\\\n'（特殊字符 #10 前面的单反斜线会被转换）



如果你执行了“搜索”或“替换”操作，则“搜索内容”或“替换内容”中的“\r \n \t \\ \xFF”将会被转换为“回车符、换行符、制表符、反斜线、ASCII 码 FF 所对应的字符”，如果 \x 之后的两个字符不是十六进制字符，则 \x 不会被转换。







“搜索”对话框中的“名称过滤”选项用来指定要过滤的节点名称，过滤条件使用正则表达式语法，只有名称与过滤条件相匹配的节点才会执行“搜索”或“替换”操作。







注意：“搜索”和“替换”操作是从数据库中获取内容进行处理的，数据库中使用的行尾符是 \n，所以你永远也搜索不到 \r 字符。



注意：如果“粘贴的内容”中含有与当前系统不匹配的行尾符，可以通过“切换到其它节点再切换回来”的方式将行尾符转换为当前系统的行尾符。错误的行尾符会导致“搜索结果显示错误”。







[ --- 导入和导出 --- ]



你可以从“文本文件”或“目录”或“数据库文件”中导入数据到当前数据库，你也可以将当前数据库中的“节点”、“分支”或“整棵树”导出到“文本文件”或“目录”或“数据库文件”中。



“导出到数据库”功能会压缩数据库中的零碎空间。



如果你将数据导出到一个已存在的数据库文件中，则目标文件中的原始数据不会被覆盖，新的数据将被追加到目标文件的尾部。



注意：导入的文件只支持 UTF8 格式的文本文件。



注意：“另存为”操作是使用“导出到数据库”功能实现的。但是“另存为”操作将会首先删除目标文件，而不会保留目标文件中的数据。



注意：“备份”功能是使用“导出到数据库”功能实现的，“备份”功能会备份“目录树”和“回收站”中的节点。







[ --- 工具 --- ]



“排序”工具可以对同级节点或子节点进行排序。







“拆分”工具可以将笔记拆分成多个子节点。



“拆分”工具中的“分隔符”是用来拆分笔记的符号，使用正则表达式语法，本程序会在笔记中搜索该“分隔符”，然后将“分隔符”前后的文本拆分成两部分，分别存入不同的子节点中。“标题”也使用正则表达式语法，本程序会在拆分后的内容中搜索“标题”字符串，找到后，会将该字符串作为子节点的标题使用。如果选中“包含分隔符”选项，则“分隔符”字符串会被包含在拆分后的文本中，否则不会包含，如果选中“添加前缀数字”选项，则会在子节点标题的前面添加数字序号，数字的个数在后面的“编辑框”中指定。







“重命名”工具可以在“节点名称”或“节点内容”中搜索字符串，然后将搜索到的字符串替换为指定内容，再使用替换后的内容重命名节点。



在“重命名”工具中，“搜索内容”和“替换内容”必须使用正则表达式。重命名操作会对当前节点及其子孙节点进行重命名操作，如果某个节点的搜索结果为空，则会忽略该节点，不对其进行重命名操作。如果选中了“作用于指定深度的节点”，则只有指定深度的节点会被重命名，不属于该深度的节点会被忽略。







“脚本”工具可以对多个节点执行“多重替换”操作。你可以在“脚本”工具里面编辑脚本，也可以使用“主程序”直接打开脚本数据库进行编辑。脚本数据库存放在 config 目录中，文件名是 script.tdb。



“脚本”工具中的“名称过滤”选项用来指定要过滤的节点名称，过滤条件使用正则表达式语法，只有名称与过滤条件相匹配的节点才会执行脚本。



你可以在“笔记栏”的右键菜单中看到“脚本”菜单，里面列出了所有的脚本名称，你可以通过它对“当前笔记”执行“脚本”操作，或对“选定的文本”执行“脚本”操作。







“脚本”的内容很简单，就是两行内容的重复，一行是要搜索的内容，一行是要替换的内容，搜索的内容必须以“srch=”开头，替换的内容必须以“repl=”开头，这样的两行内容可以重复多次，例如：



----------

srch=Dad

repl=Son



srch=Mom

repl=Daughter

----------



这个脚本会将所有的“Dad”替换为“Son”，将所有的“Mom”替换为“Daughter”。







你可以使用“case=True”来区分大小写，或用“case=False”来忽略大小写，例如：



----------

case=True



srch=Dad

repl=Son



case=False



srch=Mom

repl=Daughter

----------



case=True 是默认选项。







此外，你还可以使用“mode=”来指定搜索模式，一共有 3 种模式可以使用：



mode=General

mode=RegExpr

mode=OneToOne



mode=General 是默认选项，就是普通的搜索和替换功能。



“RegExpr”模式是使用“正则表达式”进行搜索和替换，用法如下：



----------

mode=RegExpr



srch=([a-zA-Z])([0-9])

repl=$1 $2



srch=([0-9])([a-zA-Z])

repl=$1 $2

----------



这个脚本会在所有字母和数字之间添加一个空格。



“OneToOne”模式是“一对一”的普通搜索和替换，用法如下：



----------

mode=OneToOne

case=False



srch=Dad|Mom|Cat|Chicken

repl=Son|Daughter|Dog|Duck

----------



这个脚本会将“Dad”替换为“Son”，将“Mom”替换为“Daughter”，将“Cat”替换为“Dog”，将“Chicken”替换为“Duck”。此模式不支持正则表达式。如果你想搜索“|”字符，你可以使用“\x7C”来搜索它。







另外，你还可以使用“loop=”来指定一些替换操作的循环次数，例如：



----------

mode=RegExpr



loop=9999

srch=“([^“”]*)“

repl=“$1”



srch=”([^“”]*)”

repl=”$1“

loop=End

----------



这个脚本将执行“loop=9999”和“loop=End”之间的替换操作多次，如果要搜索的内容是：



“AAA”,“BBB“,”CCC“,”DDD“



那么脚本会将其替换为：



“AAA”,“BBB”,“CCC”,“DDD”



它不会真的执行 9999 次，如果在某次循环中没有找到任何匹配的内容，则循环会被终止。如果在“loop=End”之后没有更多的脚本，则“loop=End”可以省略。你也可以像这样使用“loop=”（这里有 2 个循环，一个是从第一个“loop=9999”到第二个“loop=9999”，另一个是从第二个“loop=9999”到脚本结束）：



----------

mode=RegExpr



loop=9999

srch=“([^“”]*)“

repl=“$1”



srch=”([^“”]*)”

repl=”$1“



loop=9999

srch=‘([^‘’]*)‘

repl=‘$1’



srch=’([^‘’]*)’

repl=’$1‘

----------



每当遇到一个“Loop=n”(n>0)时，都会开始执行前一个循环。







[ --- 其它 --- ]



你可以在“选项”对话框中设置“字体名称”和“字体大小”，如果字体名称设置为空，则表示使用系统默认的字体名称，如果字体大小设置为 0，则表示使用系统默认的字体大小。



你也可以使用“Ctrl + 鼠标滚轮”或“Ctrl + Shift + 鼠标滚轮”来调整字体大小。



你可以在“亮色主题”和“暗色主题”之间进行切换，你也可以自定义各个主题的“前景色”和“背景色”。



在执行“折叠”操作时，如果当前节点没有子节点，则会折叠其“父节点”。如果按住 Shift 键不放，可以折叠到“根节点”。



在关闭目录树的情况下，你可以使用“Ctrl + PageUp”和“Ctrl + PageDown”来切换节点进行浏览。







[ --- 部分快捷键 --- ]



搜索或替换          ： Ctrl + F

前一搜索结果        ： F3

后一搜索结果        ： F4

工具                ： Ctrl + G



回收节点            ： Ctrl + Shift + Delete

删除节点            ： Alt + Shift + Delete



选择前一节点        ： Ctrl + PageUp

选择后一节点        ： Ctrl + PageDown



撤销                ： Ctrl + Z

重做                ： Ctrl + Shift + Z / Ctrl + Y



切换菜单栏          ： F5

切换工具栏          ： F6

切换状态栏          ： F7

切换目录树          ： F9  /  Alt + 1

切换信息栏          ： F10 /  Alt + 2

切换回收站          ： F8  /  Alt + 3



切换全屏            ： F11

切换满窗            ： F12



切换主题            ： Ctrl + Q / Alt + 4



帮助                ：F1 / Shift + F1







[ --- 语言文件 --- ]



你可以在 languages 目录中放置自己的“语言文件”，以实现程序的本地化。各个“语言文件”所对应的语言如下：



TomiNote.af.po    = 南非荷兰语

TomiNote.am.po    = 阿姆哈拉语

TomiNote.ar.po    = 阿拉伯语

TomiNote.ar_ae.po = 阿拉伯语（阿拉伯联合酋长国）

TomiNote.ar_bh.po = 阿拉伯语（巴林）

TomiNote.ar_dz.po = 阿拉伯语（阿尔及利亚）

TomiNote.ar_eg.po = 阿拉伯语（埃及）

TomiNote.ar_iq.po = 阿拉伯语（伊拉克）

TomiNote.ar_jo.po = 阿拉伯语（约旦）

TomiNote.ar_kw.po = 阿拉伯语（科威特）

TomiNote.ar_lb.po = 阿拉伯语（黎巴嫩）

TomiNote.ar_ly.po = 阿拉伯语（利比亚）

TomiNote.ar_ma.po = 阿拉伯语（摩洛哥）

TomiNote.ar_om.po = 阿拉伯语（阿曼）

TomiNote.ar_qa.po = 阿拉伯语（卡塔尔）

TomiNote.ar_sa.po = 阿拉伯语（沙特阿拉伯）

TomiNote.ar_sy.po = 阿拉伯语（叙利亚）

TomiNote.ar_tn.po = 阿拉伯语（突尼斯）

TomiNote.ar_ye.po = 阿拉伯语（也门）

TomiNote.as.po    = 阿萨姆语

TomiNote.az.po    = 阿塞拜疆语

TomiNote.az_az.po = 阿塞拜疆语（西里尔）

TomiNote.be.po    = 白俄罗斯语

TomiNote.bg.po    = 保加利亚语

TomiNote.bn.po    = 孟加拉语

TomiNote.bo.po    = 藏语

TomiNote.bs.po    = 波斯尼亚语

TomiNote.ca.po    = 加泰罗尼亚语

TomiNote.cs.po    = 捷克语

TomiNote.cy.po    = 威尔士语

TomiNote.da.po    = 丹麦语

TomiNote.de.po    = 德语

TomiNote.de_at.po = 德语（奥地利）

TomiNote.de_ch.po = 德语（瑞士）

TomiNote.de_de.po = 德语（德国）

TomiNote.de_li.po = 德语（列支敦士登）

TomiNote.de_lu.po = 德语（卢森堡）

TomiNote.dv.po    = 马尔代夫

TomiNote.el.po    = 希腊语

TomiNote.en.po    = 英语

TomiNote.en_au.po = 英语（澳大利亚）

TomiNote.en_bz.po = 英语（伯利兹）

TomiNote.en_ca.po = 英语（加拿大）

TomiNote.en_cb.po = 英语（加勒比海）

TomiNote.en_gb.po = 英语（英国）

TomiNote.en_ie.po = 英语（爱尔兰）

TomiNote.en_in.po = 英语（印度）

TomiNote.en_jm.po = 英语（牙买加）

TomiNote.en_nz.po = 英语（新西兰）

TomiNote.en_ph.po = 英语（菲律宾）

TomiNote.en_tt.po = 英语（特立尼达和多巴哥）

TomiNote.en_us.po = 英语（美国）

TomiNote.en_za.po = 英语（南非）

TomiNote.es.po    = 西班牙语

TomiNote.es_ar.po = 西班牙语（阿根廷）

TomiNote.es_bo.po = 西班牙语（玻利维亚）

TomiNote.es_cl.po = 西班牙语（智利）

TomiNote.es_co.po = 西班牙语（哥伦比亚）

TomiNote.es_cr.po = 西班牙语（哥斯达黎加）

TomiNote.es_do.po = 西班牙语（多米尼加共和国）

TomiNote.es_ec.po = 西班牙语（厄瓜多尔）

TomiNote.es_es.po = 西班牙语（传统）

TomiNote.es_gt.po = 西班牙语（危地马拉）

TomiNote.es_hn.po = 西班牙语（洪都拉斯）

TomiNote.es_mx.po = 西班牙语（墨西哥）

TomiNote.es_ni.po = 西班牙语（尼加拉瓜）

TomiNote.es_pa.po = 西班牙语（巴拿马）

TomiNote.es_pe.po = 西班牙语（秘鲁）

TomiNote.es_pr.po = 西班牙语（波多黎各）

TomiNote.es_py.po = 西班牙语（巴拉圭）

TomiNote.es_sv.po = 西班牙语（萨尔瓦多）

TomiNote.es_uy.po = 西班牙语（乌拉圭）

TomiNote.es_ve.po = 西班牙语（委内瑞拉）

TomiNote.et.po    = 爱沙尼亚语

TomiNote.eu.po    = 巴斯克语

TomiNote.fa.po    = 波斯语

TomiNote.fi.po    = 芬兰语

TomiNote.fo.po    = 法罗语

TomiNote.fr.po    = 法语

TomiNote.fr_be.po = 法语（比利时）

TomiNote.fr_ca.po = 法语（加拿大）

TomiNote.fr_ch.po = 法语（瑞士）

TomiNote.fr_fr.po = 法语（法国）

TomiNote.fr_lu.po = 法语（卢森堡）

TomiNote.ga.po    = 爱尔兰语

TomiNote.gd.po    = 盖尔语（苏格兰）

TomiNote.gd_ie.po = 盖尔语（爱尔兰）

TomiNote.gl.po    = 加利西亚语

TomiNote.gn.po    = 瓜拉尼语（巴拉圭）

TomiNote.gu.po    = 古吉拉特语

TomiNote.he.po    = 希伯来语

TomiNote.hi.po    = 印地语

TomiNote.hr.po    = 克罗地亚语

TomiNote.hu.po    = 匈牙利语

TomiNote.hy.po    = 亚美尼亚语

TomiNote.id.po    = 印度尼西亚语

TomiNote.is.po    = 冰岛语

TomiNote.it.po    = 意大利语

TomiNote.it_ch.po = 意大利语（瑞士）

TomiNote.it_it.po = 意大利语（意大利）

TomiNote.ja.po    = 日语

TomiNote.ka.po    = 格鲁吉亚语

TomiNote.kk.po    = 哈萨克语

TomiNote.km.po    = 高棉语

TomiNote.kn.po    = 卡纳达语

TomiNote.ko.po    = 韩语

TomiNote.ks.po    = 克什米尔语

TomiNote.la.po    = 拉丁语

TomiNote.lo.po    = 老挝语

TomiNote.lt.po    = 立陶宛语

TomiNote.lv.po    = 拉脱维亚语

TomiNote.mi.po    = 毛利语

TomiNote.mk.po    = 马其顿语（前南马其顿）

TomiNote.ml.po    = 马拉雅拉姆语

TomiNote.mn.po    = 蒙古语

TomiNote.mr.po    = 马拉地语

TomiNote.ms.po    = 马来西亚语

TomiNote.ms_bn.po = 马来西亚语（文莱）

TomiNote.ms_my.po = 马来西亚语（马来西亚）

TomiNote.mt.po    = 马耳他语

TomiNote.my.po    = 缅甸语

TomiNote.nb.po    = 挪威语（书面挪威语）

TomiNote.ne.po    = 尼泊尔语

TomiNote.nl.po    = 荷兰语

TomiNote.nl_be.po = 荷兰语（比利时）

TomiNote.nl_nl.po = 荷兰语（荷兰）

TomiNote.no.po    = 挪威语

TomiNote.or.po    = 奥里亚语

TomiNote.pa.po    = 旁遮普语

TomiNote.pl.po    = 波兰语

TomiNote.pt.po    = 葡萄牙语

TomiNote.pt_br.po = 葡萄牙语（巴西）

TomiNote.pt_pt.po = 葡萄牙语（葡萄牙）

TomiNote.rm.po    = 利托（罗曼斯语）

TomiNote.ro.po    = 罗马尼亚语

TomiNote.ro_mo.po = 罗马尼亚语（摩尔多瓦）

TomiNote.ru.po    = 俄语

TomiNote.ru_mo.po = 俄语（摩尔多瓦）

TomiNote.sa.po    = 梵文

TomiNote.sb.po    = 索布语

TomiNote.sd.po    = 信德语

TomiNote.si.po    = 僧伽罗语

TomiNote.sk.po    = 斯洛伐克语

TomiNote.sl.po    = 斯洛文尼亚语

TomiNote.so.po    = 索马里语

TomiNote.sq.po    = 阿尔巴尼亚语

TomiNote.sr.po    = 塞尔维亚语（拉丁）

TomiNote.sr_sp.po = 塞尔维亚语（西里尔）

TomiNote.sv.po    = 瑞典语

TomiNote.sv_fi.po = 瑞典语（芬兰）

TomiNote.sv_se.po = 瑞典语（瑞典）

TomiNote.sw.po    = 斯瓦希里语

TomiNote.sz.po    = 萨米语（拉普兰）

TomiNote.ta.po    = 泰米尔语

TomiNote.te.po    = 泰卢固语

TomiNote.tg.po    = 塔吉克语

TomiNote.th.po    = 泰语

TomiNote.tk.po    = 土库曼语

TomiNote.tn.po    = 茨瓦纳语

TomiNote.tr.po    = 土耳其语

TomiNote.ts.po    = 汤加语

TomiNote.tt.po    = 鞑靼语

TomiNote.uk.po    = 乌克兰语

TomiNote.ur.po    = 乌尔都语

TomiNote.uz.po    = 乌兹别克语（拉丁）

TomiNote.uz_uz.po = 乌兹别克语（西里尔）

TomiNote.ve.po    = 文达语

TomiNote.vi.po    = 越南语

TomiNote.xh.po    = 科萨语

TomiNote.yi.po    = 依地语

TomiNote.zh.po    = 中文

TomiNote.zh_cn.po = 中文（中华人民共和国）

TomiNote.zh_hk.po = 中文（香港特别行政区）

TomiNote.zh_mo.po = 中文（澳门特别行政区）

TomiNote.zh_sg.po = 中文（新加坡）

TomiNote.zh_tw.po = 中文（台湾）

TomiNote.zu.po    = 祖鲁语



