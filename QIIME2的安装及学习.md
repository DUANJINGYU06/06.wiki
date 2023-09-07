本人在微生物分析的过程中，接触到了QIIME2这一微生物分析软件，下定决心学习一下。
对于没有苹果电脑的小白来说，WINDOW11同样可以运行linux来实现QIIME2的运行。具体操作如下：
首先在设置里的系统更新中，将系统更改为开发者模式，随后如下URL的设定则可完成win系统的QIIME2安装
https://mp.weixin.qq.com/s/0PfA0bqdvrEbo62zPVq4kQ
https://docs.qiime2.org/2023.7/install/native/#miniconda

分析数据首先需要运行命令终端：
在终端中启动qiime2
conda activate qiime2-2023.2
如果需要查看目前qiime2的插件（plugin），代码为qiime --help，--为强运行。

**常用代码：**
创建工作目录：在root里创建名为qiime2-moving-pictures-tutorial的工作目录。
mkdir qiime2-moving-pictures-tutorial
进入工作目录：
cd qiime2-moving-pictures-tutorial

**数据转化：**
一般情况下，我们会获得三个源文件，metadata, barcode, sequence。
要使用QIIME2来分析的话，首先要将数据进行整合，qiime2中的对象格式为EMPSingleEndSequences。

time qiime tools import \
  --type EMPSingleEndSequences \
  --input-path emp-single-end-sequences \
  --output-path emp-single-end-sequences.qza

#--type EMPsingleEndSequences 格式转换，#--input-path 压缩包的存储路径（emp-single-end-sequences）， #--output-path 输出路径， （emp-single-end-sequences.qza）为输出后的文件名。#在整合之后的qza文件只是初步形成，具体的分类，样本对应还没有完成，因此，我们还需要对这个文件中的信息进行进一步的拆分。

**转化后的数据查看：**
qiime tools peek emp-single-end-sequences.qza

**数据拆分：**
qiime demux emp-single \
  --i-seqs emp-single-end-sequences.qza \
  --m-barcodes-file sample-metadata.tsv \
  --m-barcodes-column barcode-sequence \
  --o-per-sample-sequences demux.qza \
  --o-error-correction-details demux-details.qza

  #--i-seqs emp-single-end-sequences.qza 提取原始数据
  #--m-barcodes-file sample-metadata.tsv 匹配barcode文件，也就是之前的metadata文件
  #--m-barcodes-column barcode-sequence  匹配文件之后，提取序列及栏目信息
  #--o-per-sample-sequences demux.qza  输出名为（demux.qza）的文件，信息包括每个sample及对应序列。
  #--o-error-correction-details demux-details.qza 输出错误信息记录

**数据可视化：**

qiime demux summarize \
  --i-data demux.qza \
  --o-visualization demux.qzv

这些输出后的记录均可通过QIIME2的网页VIEW来展示
