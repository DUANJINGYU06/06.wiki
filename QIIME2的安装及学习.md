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

这之后我们需要对数据进行截取，因为有些数据与噪声会对样本分析产生不利影响。

**DADA2**

DADA2是用于检测和校正（如果有可能的话）Illumina扩增序列数据的工作流程。正如在q2-dada2插件中实现的，这个质量控制过程将过滤掉在测序数据中鉴定的任何phiX序列（通常存在于标记基因Illumina测序数据中，用于提高扩增子测序质量），并同时过滤嵌合序列。
dada2 denoise-single方法需要两个用于质量过滤的参数：--p-trim-left m，它去除每个序列的前m个碱基(如引物、标签序列barcode)；--p-trunc-len n，它在位置n截断每个序列。这允许用户去除序列的低质量区域、引物或标签序列等。为了确定要为这两个参数传递什么值，你应该查看上面由qiime demux summarize生成的demux.qzv文件中的交互质量图选项卡。

基于demux.qzv对拆分样品的统计结果，如何设置--p-trunc-len和--p-trim-left的参数值。

--p-trim-left 截取左端低质量序列，我们看上图中箱线图，左端质量都很高，无低质量区，设置为0；
--p-trunc-len 序列截取长度，也是为了去除右端低质量序列，我们看到大于120以后，质量下降极大，甚至中位数都下降至20以下，需要全部去除，综合考虑决定设置为120。
单端序列去噪, 输入样本拆分后结果；去除左端 0 bp (--p-trim-left，有时用于切除低质量序列、barocde或引物)，序列切成 120 bp 长(--p-trunc-len)；生成代表序列、特征表和去噪过程统计

time qiime dada2 denoise-single \
  --i-demultiplexed-seqs demux.qza \
  --p-trim-left 0 \
  --p-trunc-len 120 \
  --o-representative-sequences rep-seqs-dada2.qza \
  --o-table table-dada2.qza \
  --o-denoising-stats stats-dada2.qza
 # 实际计算时间，即受服务器配置影响，还受同台服务器上任务量影响

qiime metadata tabulate \
  --m-input-file stats-dada2.qza \
  --o-visualization stats-dada2.qzv

**Deblur**