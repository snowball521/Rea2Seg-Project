Paper Code Dataset Bench

# Abstract
The rapid development of pretrained foundation models has
enabled more general image segmentation. Multimodal Large Language Models （MLLMs） have been widely explored for image segmentation with complex queries that require high-level reasoning. Despite promising
progress, existing methods are often constrained by limited training data
and the gap between MLLMs and mask generation modules. To better
transfer MLLMs' perception and reasoning ability to complex
reasoning-based segmentation tasks, we propose a two-stage framework,
Rea$^2$Seg, for mask generation and selection. 
Specifically, the framework
first identifies potential regions as candidate masks based on the
attention maps of a segmentation MLLM. It then employs an MLLM to
reason over the question and candidate masks and assign a score to each
mask. The final segmentation result is obtained by reranking the
candidates and selecting the highest-scoring mask, reformulating image
segmentation as candidate discovery followed by discriminative mask
selection.

We also observe that a large portion of questions in existing benchmarks
focus on commonsense reasoning and do not fully require joint visual
observation and reasoning. To address this issue, we introduce a new
benchmark, ReasonSeg-SGDR, which comprehensively evaluates a model's
perception, grounding, and reasoning abilities across multiple dimensions,
including discriminative recognition, spatial reasoning, geometric
reasoning, and multi-step reasoning, with fine-grained mask annotations.

In addition, we collect a 16K-sample training dataset for reasoning
segmentation with detailed chain-of-thought annotations. We further
convert this dataset into a mask-scoring dataset to enhance MLLMs'
ability to jointly understand language queries and visual masks, reason
over them, and assign accurate mask scores. 

Experimental results on
ReasonSeg-SGDR and ReasonSeg demonstrate the effectiveness of Rea$^2$Seg
as a unified mask generation and selection framework.

# Method Overview
rea2seg figure

# ReasonSeg-SGDR Overview
benchmark figure

benchmark table 
\caption{
\textbf{Summary of our benchmark}.
}
\label{tab:benchmark-overview}
\begin{tabular}{p{3cm} >{\raggedright\arraybackslash}p{5cm} p{2.5cm} c}
\toprule
\textbf{Reasoning Types} & \textbf{Component Categories} & \textbf{Sources} & \textbf{\# Samples} \\
\midrule
Discriminative & Camouflage, Occlusion, Thin & CAMO \cite{le2019anabranch}, OCHuman \cite{zhang2019pose2seg}, ThinObject5K \cite{liew2021deep}, MMCSBench \cite{zhang2025mmcsbench}  & 278 \\
\midrule
Geometric & Relative size, Relative position, Ordinal relation, Shared attributes & CLEVR-Ref+ \cite{liu2019clevr} & 396 \\
\midrule
Spatial & Spatial relation, Relative distance, Counting & EntitySeg \cite{Qi_2023_EntitySeg} & 270 \\
\midrule
Multi-step & Visual detail, OCR, Part-instance Relation, Spatial Relation, Comparative, Commonsense & MME \cite{fu2025mme}, VCR \cite{zellers2019vcr}, EntitySeg \cite{Qi_2023_EntitySeg}, gRefCOCO \cite{liu2023gres}, MASKGROUPS-HQ\cite{cao2025refer} & 245  \\
\bottomrule
\end{tabular}


# Rea2Seg-16K Sample Demo
rea2seg figure

# Performance

\begin{table}[t]
\centering
\scriptsize
\setlength{\tabcolsep}{2.5pt}
\caption{\textbf{Comparison on ReasonSeg-SGDR benchmark.} The best results are shown in \textbf{bold}, and the second-best results are \underline{underlined}. The \colorbox{lightgray!20}{gray line} indicates our results obtained by selecting the best mask from the top-3 candidates after reranking.}
\label{tab:ours_results}
\vspace{-3mm}
\begin{adjustbox}{max width=\linewidth,center}
\begin{tabularx}{\linewidth}{
>{\hsize=1.07\hsize\raggedright\arraybackslash}X  % 增加权重，例如1.3倍
>{\hsize=0.93\hsize\raggedright\arraybackslash}X  % 相应减小第二列权重，保证两者hsize之和为列数
cccccccccc}
\toprule
\multirow{2}{*}{\textbf{Method}} &
\multirow{2}{*}{\textbf{Model}} &
\multicolumn{2}{c}{\textbf{Disc.}} &
\multicolumn{2}{c}{\textbf{Geo.}} &
\multicolumn{2}{c}{\textbf{Spatial}} &
\multicolumn{2}{c}{\textbf{Multi.}} & 
\multicolumn{2}{c}{\textbf{Avg.}} \\
\cmidrule(lr){3-4}
\cmidrule(lr){5-6}
\cmidrule(lr){7-8}
\cmidrule(lr){9-10}
\cmidrule(lr){11-12}
& & gIoU & cIoU & gIoU & cIoU & gIoU & cIoU & gIoU & cIoU & gIoU & cIoU \\
\midrule

LISA~\cite{lai2024lisa} & LLaVA-v1-7B & 26.9 & 16.9 & 25.1 & 19.3 & 28.4 & 24.1 & 28.4 & 19.2 & 27.2 & 19.9 \\
CoReS~\cite{bao2024cores} & LLaVA-v0-7B & \underline{34.3} & \underline{39.0} & 25.3 & 17.9 & 38.6 & 28.9 & 34.4 & \underline{22.4} & 33.2 & \underline{27.1} \\
SESAME~\cite{wu2024see} & LLaVA-v1.5-7B & 21.7 & 7.3 & 25.5 & 21.9 & 36.0 & 28.6 & 33.3 & 18.7 & 29.1 & 19.1 \\
READ~\cite{qian2025reasoning} & LLaVA-v1.5-7B & 27.6 & 15.2 & \underline{29.3}  & \underline{22.7} & \underline{46.5} & \underline{36.9} & \underline{34.8} & 21.3 & \underline{34.6} & 24.0 \\
\rowcolor{green!5}\textbf{{\method} (Top 1)} & LLaVA-v1.5-7B & \bf 44.5 & \bf 56.1 & \bf 60.0 & \bf 49.9 & \bf 56.4 & \bf 48.8 & \bf 41.6 & \bf 28.7 & \bf 50.6 & \bf 45.9 \\
\textbf{{\method} (Top 3)} & LLaVA-v1.5-7B & 51.9 & 62.3 & 64.9 & 53.7 & 65.6 & 57.7 & 51.1 & 40.7 & 58.4 & 53.6 \\
\midrule

LENS-CoT~\cite{zhu2025lens} & Qwen2.5-VL-3B & 45.9 & 34.5 & 46.7 & 30.8 & 49.3 & 39.8 & 40.8 & 24.0 & 45.7 & 32.3 \\
Seg-Zero~\cite{liu2025seg} & Qwen2.5-VL-7B & 45.5 & 44.0 & 44.0 & \underline{48.2} & \bf 62.0 & \bf 51.3 & \bf 51.6 & \bf 42.2 & 50.7 & \underline{46.4} \\
GPT-5-mini & Qwen2.5-VL-3B & \textbf{51.9} & \textbf{60.2} & \underline{68.3} & 29.8 & 54.7 & 35.9 & 43.7 & 21.7 &  \underline{54.7} & 36.9 \\
\rowcolor{green!5}\textbf{{\method} (Top 1)} & Qwen2.5-VL-3B & \underline{48.9} & \underline{48.8} & \textbf{73.1} & \textbf{61.8} & \underline{58.8} & \underline {49.8} & \underline{45.4} & \underline{32.2} & \textbf{56.6} & \textbf{48.2} \\
\textbf{{\method} (Top 3)} & Qwen2.5-VL-3B & 56.8 & 59.4 & 78.6 & 56.0 & 67.6 & 62.1 & 55.0 & 43.4 & 64.5 & 55.2 \\
\bottomrule
\end{tabularx}
\end{adjustbox}
\end{table}

\begin{table}[t]
\centering
\setlength{\aboverulesep}{0.4ex}
\setlength{\belowrulesep}{0.4ex}
\setlength{\tabcolsep}{0.35cm}
\caption{\textbf{Comparison on the ReasonSeg benchmark.} The best results are shown in \textbf{bold}, and the second-best results are \underline{underlined}. The \colorbox{lightgray!20}{gray line} indicates our results obtained by selecting the best mask from the top-3 candidates after reranking.}
\label{tab:reasonseg_results}
\vspace{-3mm}
\begin{tabular}{l p{2.4cm} c c c c}
\toprule
\multirow{2}{*}{\centering Method} & \multirow{2}{*}{\centering Model} & \multicolumn{2}{c}{ReasonSeg-Val} & \multicolumn{2}{c}{ReasonSeg-Test} \\
\cmidrule(lr){3-4} \cmidrule(l){5-6}
& & gIoU & cIoU & gIoU & cIoU \\
\midrule
LISA~\cite{lai2024lisa} & LLaVA-v1.5-7B & 53.6 & 52.3 & 48.7 & 48.8 \\
LISA (ft) & LLaVA-v1.5-7B & \underline{61.3} & \underline{62.9} & 55.6 & 56.9 \\
READ~\cite{qian2025reasoning} (ft) & LLaVA-v1.5-7B & 59.8 & \bf 67.6 & \underline{58.5} & \underline{58.6}  \\
\rowcolor{green!5}\textbf{{\method} (Top 1)} & LLaVA-v1.5-7B & \bf 61.8 & 56.0 & \bf 60.3 & \bf 59.2 \\
\textbf{{\method} (Top 3)} & LLaVA-v1.5-7B & 67.5 & 60.2 & 65.5 & 64.8 \\

\midrule
RSVP~\cite{lu2025rsvp} & Qwen2-VL-7B & 58.6 & 48.5 & 56.6 & 51.6 \\
LENS~\cite{zhu2025lens} (ft) & Qwen2.5-VL-3B & 62.1 & \underline {64.9} & 57.2 & \underline{58.0} \\
UniPixel~\cite{liu2025unipixel} & Qwen2.5-VL-3B & \underline{64.0} & 56.2 & -- & -- \\
COPRS~\cite{lu2025coprs} & Qwen2.5-VL-3B & 61.3 & 60.6 & 57.8 & 52.7 \\
Seg-R1~\cite{you2025seg} & Qwen2.5-VL-3B & 60.8 & 56.2 & 55.3 & 46.6 \\
Seg-Zero~\cite{liu2025seg} & Qwen2.5-VL-7B & 62.6 & 62.0 & 57.5 & 52.0 \\
SAM-R1~\cite{huang2025sam} & Qwen2.5-VL-7B & \underline{64.0} & 55.8 & \underline{60.2} & 54.3 \\
\rowcolor{green!5}\textbf{{\method} (Top 1)} & Qwen2.5-VL-3B & \bf 64.0 & \bf 65.6 & \bf 62.1 & \bf 62.3 \\
\textbf{{\method} (Top 3)} & Qwen2.5-VL-3B & 68.4 & 70.0 & 66.6 & 65.5 \\

\bottomrule
\end{tabular}
\vspace{-2mm}
\end{table}

# BibTeX

This is the main flow I want my paper webpage be link.
You need to use placeholder for links and figures.