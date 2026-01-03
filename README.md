代码说明：本研究的完整实验代码已托管至 GitHub 仓库。核心文件为 Attention_LSTM_Stock_Demo.ipynb，该脚本包含完整的端到端实验流程：
Data Processing：负责从 Yahoo Finance 接口拉取数据，执行缺失值处理、Min-Max 归一化及时间序列切片。
Model Architecture：定义了 Attention 自定义层类，并构建了对比实验所需的 Standard LSTM 与 Attention-LSTM 两种模型架构。
Evaluation：集成了模型训练、损失函数收敛曲线绘制、三项核心指标（RMSE, MAE, MAPE）计算及最终的价格趋势对比图生成。
实验环境配置：
编程语言: Python 3.8+
深度学习框架: TensorFlow 2.x (Keras Backend)
依赖库清单: yfinance, numpy, pandas, scikit-learn, matplotlib。
