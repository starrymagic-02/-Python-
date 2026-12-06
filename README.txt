前端运行：打开PyCharm（需要先运行爬虫功能、电影数据基础分析功能、电影评论分析功能与建立数据库    或使用现成分析结果）
	       1.切换到Python 3.11 virtual解释器版本
	       2.右键app.py
	       3.在终端中打开
                 4.输入   streamlit run app.py
                 5.运行成功后自动打开浏览器与页面：http://localhost:8501/

后端运行：打开PyCharm（需先建立数据库）
                 1.切换到Python 3.14 PyCharmMiscProject解释器版本
                 2.若要使用爬虫功能，则运行 run_all.py（需先建立数据库）
                 3.若要进行电影数据基础分析功能，则运行 data_clean.py与visual_analysis.py（需先建立数据库、运行爬虫功能）
	       4.若要进行电影评论分析功能，则运行run_comment_analysis.py（需先建立数据库、运行爬虫功能、电影数据基础分析功能）
	       
启动MySQL：打开MySQL目录
                      1.打开MySQL Server 5.1文件夹
         		  2.双击运行MySQL Server 5.1.ink
	            3.输入 1234
	            4.打开MySQL-Front文件夹
                      5.运行MySQL-Front.exe
                      6.在连接管理页面输入：
                         名称：analysis
                         主机：localhost
                         端口：3306
                         连接类型：内建
                         用户：douban_user
                         密码：1234
                      7.导入数据库（若想使用已爬取的数据）
                         在MySQL主界面左上角点击 文件-导入-选择该系统文件夹内的MySQL文件夹-导入douban_movie.sql