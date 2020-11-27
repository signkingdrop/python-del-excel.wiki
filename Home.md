Welcome to the python-del-excel wiki!

#定义一个类
class demo(object): 
    def __init__(self):
        window = tk.Tk() # 创建一个软件窗口
        window.geometry('240x160') # 设置窗口大小
        window.title('Excel文件处理') # 设置窗口名称
        
        # 创建一个按钮,按钮放在window窗口上
        # 按钮上的字是“选择文件”,按下后触发功能“cho_files”函数
        self.bo_cho = tk.Button(window, text='选择文件', command=self.cho_files)
        
        self.bo_deal = tk.Button(window, text='处理文件', command=self.deal_files)
        
        # 创建一个标签
        lable1 = tk.Label(window, text='可在下方输入需要排除的关键词,空格隔开')
        
        # 创建一个多行文本框,放在window窗口上
        self.Text_word = tk.Text(window)
        
        # 往多行文本框插入文字“京东 自营 旗舰店 以上”
        self.Text_word.insert('insert', '京东 自营 旗舰店 以上')
        
        # 放置按钮等部件（之前只是创建,没有放置）
        # pack是一种布局方式,叫“相对布局”。
        # 还有其他布局方式：place(绝对布局,就是像输入坐标一样布局)
        # grid(网格布局,把界面分为行行列列来布局)
        self.bo_cho.pack()
        self.bo_deal.pack()
        lable1.pack()
        self.Text_word.pack()
        
        self.file = None # 定义一个变量,来接收单个文件,例：'D:/product/文件1.xls'
        self.files = None # 来接收多个文件,例：('D:/product/文件1.xls', 'D:/product/文件2.xls')
        self.file_name = None # 用来接收文件名称,例：‘文件1.xls’
        self.files_path = None # 用来接收文件的路径,例：‘D:/product/’
        
        # dataFrame 为一种数据格式,有行和列
        # 新建一个表格,表头为“竞争激烈度”等,有两行为“0”的数据
        self.content = pd.DataFrame(
            {'竞争激烈度': ['0', '0'], '关键词': ['0', '0'], '搜索指数': ['0', '0'], '全网商品数': ['0', '0']})
    		    
        tk.mainloop() # 开启窗口循环

    def cho_files(self): # 创建功能：选择文件
        pass # 先写个名字,之后再写具体功能

    def deal_files(self): # 创建功能：处理多个文件
        pass # 同上

    def deal_file(self, file): # 创建功能：处理单个文件
        pass # 同上

if __name__ == __name__:
    demo()