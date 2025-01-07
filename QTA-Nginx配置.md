# nigix docker-compose.yaml
```
version: "3.0"
services:
  nginx:
    container_name: nginx
    image: nginx
    volumes:
      - /var/log/qta/log:/tmp
      - /etc/localtime:/etc/localtime
      - ./conf/default.conf:/etc/nginx/conf.d/default.conf
      - ./conf/mime.types:/etc/nginx/mime.types
    ports:
      - "4000:80/tcp"
    restart: always
```

## default.conf
```
# root@banghui:~/docker/nginx/conf# cat default.conf 
server {
    listen       80;
    listen  [::]:80;
    server_name  localhost;

    #access_log  /var/log/nginx/host.access.log  main;
    
    charset utf8,gbk,;
    #charset 'utf-8';
    #root  /usr/share/nginx/html; #显示的根索引目录，注意这里要改成你自己的，目录要存在 

#    location ~ /edu/ {
#        proxy_pass http://192.168.109.248:8080;
#    }
#    location ~ .*\.(js|css)?$ {
#        expires 12h;
#        proxy_pass http://192.168.109.248:8080;
#    }
#    location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|svg|woff2|map)?$ {
#        expires 12h;
#        proxy_pass http://192.168.109.248:8080;
#    }
#    # 后端接口通过https监听的端口做个反向代理就好啦
#    location /api {
#        proxy_pass http://192.168.109.248:8080; # 你的接口地址
#        proxy_set_header X-Real-IP $remote_addr;
#        proxy_set_header Host $host;
#        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
#    }

root /tmp;
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;
        add_header Cache-Control no-store;

}

```

## mime.types 
```
root@banghui:~/docker/nginx/conf# cat mime.types 

types {
    text/html                                        html htm shtml;
    text/plain                                       log;
    text/css                                         css;
    text/xml                                         xml;
    image/gif                                        gif;
    image/jpeg                                       jpeg jpg;
    application/javascript                           js;
    application/atom+xml                             atom;
    application/rss+xml                              rss;

    text/mathml                                      mml;
    text/plain                                       txt;
    text/vnd.sun.j2me.app-descriptor                 jad;
    text/vnd.wap.wml                                 wml;
    text/x-component                                 htc;

    image/avif                                       avif;
    image/png                                        png;
    image/svg+xml                                    svg svgz;
    image/tiff                                       tif tiff;
    image/vnd.wap.wbmp                               wbmp;
    image/webp                                       webp;
    image/x-icon                                     ico;
    image/x-jng                                      jng;
    image/x-ms-bmp                                   bmp;

    font/woff                                        woff;
    font/woff2                                       woff2;

    application/java-archive                         jar war ear;
    application/json                                 json;
    application/mac-binhex40                         hqx;
    application/msword                               doc;
    application/pdf                                  pdf;
    application/postscript                           ps eps ai;
    application/rtf                                  rtf;
    application/vnd.apple.mpegurl                    m3u8;
    application/vnd.google-earth.kml+xml             kml;
    application/vnd.google-earth.kmz                 kmz;
    application/vnd.ms-excel                         xls;
    application/vnd.ms-fontobject                    eot;
    application/vnd.ms-powerpoint                    ppt;
    application/vnd.oasis.opendocument.graphics      odg;
    application/vnd.oasis.opendocument.presentation  odp;
    application/vnd.oasis.opendocument.spreadsheet   ods;
    application/vnd.oasis.opendocument.text          odt;
    application/vnd.openxmlformats-officedocument.presentationml.presentation
                                                     pptx;
    application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
                                                     xlsx;
    application/vnd.openxmlformats-officedocument.wordprocessingml.document
                                                     docx;
    application/vnd.wap.wmlc                         wmlc;
    application/wasm                                 wasm;
    application/x-7z-compressed                      7z;
    application/x-cocoa                              cco;
    application/x-java-archive-diff                  jardiff;
    application/x-java-jnlp-file                     jnlp;
    application/x-makeself                           run;
    application/x-perl                               pl pm;
    application/x-pilot                              prc pdb;
    application/x-rar-compressed                     rar;
    application/x-redhat-package-manager             rpm;
    application/x-sea                                sea;
    application/x-shockwave-flash                    swf;
    application/x-stuffit                            sit;
    application/x-tcl                                tcl tk;
    application/x-x509-ca-cert                       der pem crt;
    application/x-xpinstall                          xpi;
    application/xhtml+xml                            xhtml;
    application/xspf+xml                             xspf;
    application/zip                                  zip;

    application/octet-stream                         bin exe dll;
    application/octet-stream                         deb;
    application/octet-stream                         dmg;
    application/octet-stream                         iso img;
    application/octet-stream                         msi msp msm;

    audio/midi                                       mid midi kar;
    audio/mpeg                                       mp3;
    audio/ogg                                        ogg;
    audio/x-m4a                                      m4a;
    audio/x-realaudio                                ra;

    video/3gpp                                       3gpp 3gp;
    video/mp2t                                       ts;
    video/mp4                                        mp4;
    video/mpeg                                       mpeg mpg;
    video/quicktime                                  mov;
    video/webm                                       webm;
    video/x-flv                                      flv;
    video/x-m4v                                      m4v;
    video/x-mng                                      mng;
    video/x-ms-asf                                   asx asf;
    video/x-ms-wmv                                   wmv;
    video/x-msvideo                                  avi;
}
```


***

# robot.py
```python
# -*- coding: utf-8 -*-
"""
@author     : sunbanghui
@createTime : 2025-01-06
"""

import urllib.request as urllib2
import json
import base64
import hashlib
import ssl

ssl._create_default_https_context = ssl._create_unverified_context  # fix SSL issue


def md5sum(filename):
    # fd = open(filename, "r")
    # fcont = None
    with open(filename, "rb") as f:
        fcont = f.read()
    f.close()
    fmd5 = hashlib.md5(fcont)
    return fmd5.hexdigest()


class QyWechat(object):

    def __init__(self, key, proxy="", is_ssl=True):
        self.key = key
        if is_ssl:
            self.url = "https://qyapi.weixin.qq.com"
        else:
            self.url = "http://qyapi.weixin.qq.com"
        self.send_url = "%s/cgi-bin/webhook/send?key=%s" % (self.url, self.key)
        self.__proxy = proxy

    def update_key(self, key):
        self.key = key
        self.send_url = "%s/cgi-bin/webhook/send?key=%s" % (self.url, self.key)

    def set_proxy(self, proxy):
        self.__proxy = proxy

    def get_text_data(self, content, m_list=None, mm_list=None):
        """
        将输入文本转换为企业微信的请求格式
        :param content: 文本内容，最长不超过2048个字节，必须是utf8编码
        :param m_list:  userid的列表，提醒群中的指定成员(@某个成员)，
                        @all表示提醒所有人，如果开发者获取不到userid，可以使用mentioned_mobile_list
        :param mm_list: 手机号列表，提醒手机号对应的群成员(@某个成员)，@all表示提醒所有人
        :return:
        """
        if isinstance(m_list, str):
            m_list = [m_list]

        if isinstance(mm_list, str):
            mm_list = [mm_list]

        data = {
            "msgtype": "text",
            "text": {
                "content": content
            }
        }

        if m_list is not None and len(m_list) > 0:
            data["text"]["mentioned_list"] = m_list
        if mm_list is not None and len(mm_list) > 0:
            data["text"]["mentioned_mobile_list"] = m_list

        return data

    def get_markdown_data(self, content):
        """
         将输入markdown文本转换为企业微信的请求格式，markdown不支持@。
        :param content:
        :return:
        """
        data = {
            "msgtype": "markdown",
            "markdown": {
                "content": content
            }
        }
        return data

    def get_image_data(self, base64_data, md5):
        data = {
            "msgtype": "image",
            "image": {
                "base64": base64_data,
                "md5": md5
            }
        }
        return data

    def get_news_data(self, title, target_url, desc=None, pic_url=None):
        data = {
            "msgtype": "news",
            "news": {
                "articles": [
                    {
                        "title": title,
                        "url": target_url
                    }
                ],

            }
        }
        if desc is not None:
            data["news"]["articles"][0]["description"] = desc
        if pic_url is not None:
            data["news"]["articles"][0]["picurl"] = pic_url
        return data

    def send_msg(self, data):
        """
        使用post方法，向企业微信发送消息
        :param data: 发送消息内容，为字典类型，通过get_xxx_data获得
        :return:企业微信返回的json消息，如：{u'errcode': 0, u'errmsg': u'ok'}
        """
        # print data
        if len(self.__proxy) > 0:
            proxy = urllib2.ProxyHandler({'http': self.__proxy})
            opener = urllib2.build_opener(proxy)
            urllib2.install_opener(opener)
        post_json = json.dumps(data)
        print("url :%s, \ndata :%s" % (self.send_url, post_json))
        print("proxy : %s" % self.__proxy)        
        print(post_json.encode("utf-8").decode("unicode-escape"))        
        rsp = urllib2.urlopen(self.send_url, post_json.encode("utf-8")).read()
        # print rsp
        return json.loads(rsp)

    def send_image(self, img_path):
        md5 = md5sum(img_path)
        with open(img_path, "rb") as f:
            # b64encode是编码，b64decode是解码
            base64_data = base64.b64encode(f.read())
            # base64.b64decode(base64data)
            # print base64_data
        self.send_msg(self.get_image_data(base64_data, md5))

    def md_add_font(self, msg, font_type="comment"):
        """
        @msg: 消息内容
        @font_type:
            <font color="info">绿色</font>
            <font color="comment">灰色</font>
            <font color="warning">橙红色</font>
        """
        # msg_list = msg.split("\n")
        ret_msg = ""
        for m in msg.split("\n"):
            ret_msg += '<font color="%s">%s</font>' % (font_type, m)
            ret_msg += "\n"
        # return '<font color="%s">%s</font>' % (font_type, msg)
        return ret_msg[:-1]

    def md_add_bold(self, msg):
        """
        @msg: 消息内容
        """
        # msg_list = msg.split("\n")
        ret_msg = ""
        for m in msg.split("\n"):
            ret_msg += '**%s**' % (m)
            ret_msg += "\n"
        return ret_msg[:-1]
        # return '**%s**' % (msg)

    def md_add_header(self, msg, head_level=1):
        head_level = min(head_level, 6)
        prefix = "#" * head_level
        return "%s %s" % (prefix, msg)


if __name__ == "__main__":
    # key = ""  # 个人调试专用key
    pass

```

# runtest.py
```python
# -*- coding:utf-8 -*-
"""
@author: sunbanghui
@time: 2025-01-06
@desc: 执行用例(send_report使用，个人调试请勿使用!!!!)
"""
import six
import os
import shlex
import subprocess
import sys
import shutil
import traceback
import time
from datetime import datetime
from robot import QyWechat


import sys
import importlib
importlib.reload(sys)

KEY = ''  # 机器人key

ENV_NAME = u"[测试环境信息](http://www.baidu.com) "
ENV_INFO = u"[查看日志入口](http://10.13.41.149:4000/banghuiautotestlogs/)"  # 环境信息
RESULT_INFO = u"[点击查看详情](http://10.13.41.149:4000/banghuiautotestlogs/"  # 测试结果详情

RUN_TAGS = ['read']

EXCLUDED_TAGS = []  # 需要排除的tags

SEND_ROBOT_MSG = True


# SEND_ROBOT_MSG = False


def get_report_result(files=None):
    """获取结果"""
    search_key = 'qta_report_data ='
    files = files if files else 'test_result/qta-report.js'
    with open(files, 'r') as f1:
        result = f1.readlines()
    if result:
        i = [item for item in result if search_key in item][0]
        summary_str = i.split(search_key)[-1]
        if "true" or "false" in summary_str:
            summary_str = summary_str.replace("true", '"true"')
            summary_str = summary_str.replace("false", '"false"')
        summary_json = eval(summary_str)
        summary = summary_json['summary']
        testcase_total_run = summary['testcase_total_run']
        testcase_passed = summary['testcase_passed']
        start_time = summary['start_time']
        end_time = summary['end_time']
        return testcase_total_run, testcase_passed, start_time, end_time


def send_msg_robot(total, passed, start, end, env_name, key, log_dir):
    """send_msg or email"""
    # key = ''
    robot = QyWechat(key=key)

    def time_elapsed(stime, etime):
        """
        :param stime:  start_time in format: '%Y-%m-%d %H:%M:%S'
        :param etime:  end_time in format: '%Y-%m-%d %H:%M:%S'
        :return:  time elapsed in seconds
        """
        tic = datetime.strptime(stime, "%Y-%m-%d %H:%M:%S")
        toc = datetime.strptime(etime, "%Y-%m-%d %H:%M:%S")
        # return (toc - tic).seconds
        # ====
        sp_seconds = int((toc - tic).total_seconds())
        minutes, seconds = divmod(sp_seconds, 60)
        hours, minutes = divmod(minutes, 60)
        if hours > 0:
            return f"{hours:02d}h.{minutes:02d}m.{seconds:02d}s"
        elif minutes > 0:
            return f"{minutes:02d}m.{seconds:02d}s"
        else:
            return f"{seconds:02d}s"

    total_case_num = total  # 总用例数
    pass_case_num = passed  # 通过数
    start_time = start
    end_time = end

    msg_list = []  # 定义消息体
    elapsed = time_elapsed(start_time, end_time)
    pass_rate = round(float(pass_case_num) / float(total_case_num) * 100, 2)  # 通过率
    # 消息Title
    msg = "Total: %s,  Pass: %s,  Fail: %s,  Case: %s, Time: %s, Rate: %s%%" % \
          (total_case_num, pass_case_num, total_case_num - pass_case_num, total_case_num, elapsed, str(pass_rate),)
    # 根据通过率设置Color
    if pass_rate == 0:
        msg = robot.md_add_font(msg, "comment")
    if 0 < pass_rate < 100:
        msg = robot.md_add_font(msg, "warning")
    else:
        msg = robot.md_add_font(msg, "info")

    msg_list.append("> %s " % msg)
    msg_cnt = len(msg_list) / 20  # 设置消息体超过20行, 分页消息发送
    if six.PY2:
        cycle = msg_cnt + 1
    else:
        cycle = int(msg_cnt) + 1
    for i in range(cycle):
        content = u"%s 自动化汇总:" % env_name
        content = robot.md_add_bold(content)
        content = robot.md_add_header(content, 4)
        content += "\n"
        content += robot.md_add_header(
            robot.md_add_bold(u"总用例: %s, 通过率: %s%%" % (str(total_case_num), str(pass_rate))), 4)

        # 测试时间
        elapsed = u"\nStartTime: %s\nEnd  Time: %s" % (start_time, end_time)
        content += robot.md_add_font(elapsed, "comment")

        if ENV_INFO:
            content += "\n" + ENV_INFO
        content += "\n"
        tmp_msg_list = msg_list[i * 20: (i + 1) * 20]
        content += "\n".join(tmp_msg_list)
        content += "\n> %s" % log_dir
        data = robot.get_markdown_data(content)
        print("\n========================================================\n%s" \
              "\n========================================================\n" % content)
        robot.send_msg(data)


def run_test():
    test_names = "banghiu_test"  # 用例集主目录名称（和lib同级）
    report_names = "AutoTest"
    test_result_dir = './test_result'  # 本次执行结果存放目录名
    report_type = "html"  # 定义报告类型，请默认使用html

    log_save_dir = "/var/log/qta/log/banghuiautotestlogs"  # 存储日志目录
    result_file = "qta-report.js"  # 取结果文件，必须为HTML报告
    log = "log"

    # 决对路径
    test_result_dir = os.path.abspath(test_result_dir)
    test_result_file = os.path.abspath(test_result_dir + '/' + result_file)
    log_save_dir = os.path.abspath(log_save_dir)
    log_dir = os.path.abspath(log_save_dir) + "/"

    # # 运行前，清理存量日志
    if os.path.isdir(test_result_dir):
        shutil.rmtree(test_result_dir)

    # # 执行测试
    # step1. 组装执行的command
    cmdline = "python manage.py runtest "
    if report_type.upper() == "HTML":
        # 组装需要排除的tags
        excluded_tag = []
        for tag in EXCLUDED_TAGS:
            excluded_tag.append('--excluded-tag %s' % tag)
        excluded_tag = str(excluded_tag).strip("[ ]").replace(',', "").replace("'", "")

        # 组装需要执行的tags
        need_run_tag = []
        for run_tag in RUN_TAGS:
            need_run_tag.append('--tag %s' % run_tag)
        need_run_tag = str(need_run_tag).strip("[ ]").replace(',', "").replace("'", "")

        # cmdline += " %s %s %s --report-type html -w %s --report-args \"--title %s --display " \
        #            "passed --display failed --display error --display filtered \" " \
        #            % (test_names, excluded_tag, need_run_tag, test_result_dir, report_names.upper())

        # 新方式
        cmdline += "--config-file test.json"
    # python manage.py runtest testdrgtestcase --tag crm --report-type html -w test_result --report-args --title DRGTEST --display passed --display failed --display error
    print(sys.stdout, "cmdline: %s" % cmdline.encode('utf-8'))
    print(sys.stdout, u"========================================================")
    tmp_info = u"[Testcases] %s\n[Directory] %s\nTest Running..." % (test_names, test_result_dir)
    print(sys.stdout, tmp_info.encode("utf-8"))
    # step2. RUN
    if six.PY2:
        proc = subprocess.Popen(shlex.split(cmdline.encode("utf-8")))
    else:
        proc = subprocess.Popen(shlex.split(cmdline))
    proc.communicate()
    # step3. Print
    print(sys.stdout, u"========================================================")
    print(sys.stdout, u"[TestReport URL] %s" % test_result_dir + "/qta-report.html")

    # # 运行后，存储本次执行结果到log_save_dir
    # step1. 读取结果，获取时间，用于后续创建日志目录
    MM, DD = None, None
    if os.path.isdir(test_result_dir):
        if os.path.isfile(test_result_file):
            _total, _pass, _stime, _etime = get_report_result(test_result_file)
            MM, DD = str(_stime).split(" ")[0].replace("-", ''), str(_stime).split(" ")[-1].replace(":", '')
            # -----step. Send msg----- #
            if SEND_ROBOT_MSG:
                send_msg_robot(_total, _pass, _stime, _etime, ENV_NAME, KEY,
                               RESULT_INFO + MM + "/" + DD + "/qta-report.html)")
            # -----step. Send msg----- #
            print("RUN Time:", MM, DD)
    # step2. 创建日志目录
    if MM is not None and DD is not None:
        if os.path.isdir(log_dir + MM) is False:
            print("创建日志目录: %s" % log_dir + MM)
            os.makedirs(log_dir + MM)
        # step3. 移动本次日志到指定日志目录（var）
        if os.path.isdir(log_dir + MM) and os.path.isdir(test_result_dir):
            try:
                shutil.move(test_result_dir, log_dir + MM + "/" + DD)
            except Exception as ex:
                print(ex, traceback.format_exc())


if __name__ == '__main__':
    CURRENT_TIME = time.strftime("%Y-%m-%d %H:%M:%S", time.localtime())
    print("\n\n当前时间为:%s\t[执行开始]" % CURRENT_TIME)
    print(u"********************************************************")
    run_test()
    print(u"********************************************************")
    print("当前时间为:%s\t[执行结束]" % CURRENT_TIME)

```