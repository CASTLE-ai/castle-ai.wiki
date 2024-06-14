1. 先把檔案放到 google drive

2. 點擊 Colab 的圖標

<img width="365" alt="image" src="https://github.com/CASTLE-ai/castle-ai/assets/23432780/6ee3402d-1c16-4b24-84db-81ed21ab40e3">

3. 執行全部程式碼

4. 使用Gradio 提供的 臨時 link，連進去你的 CASTLE GUI

<img width="713" alt="image" src="https://github.com/CASTLE-ai/castle-ai/assets/23432780/94e0c831-9687-497e-9ef9-a3fc88267730">


<img width="1237" alt="image" src="https://github.com/CASTLE-ai/castle-ai/assets/23432780/e80fba74-d8a4-4bee-85d7-57e77836f606">

5. 新增 Project 或是開啟舊 Project

6. 新增 Video ，由於 Gradio 提供的 Link 上傳下載速度很低，所以這裡透過 Google Drive 新增 Video。
先找到 `Add Server Videos: Storage Location`，填入 `/content/drive/MyDrive`

<img width="343" alt="image" src="https://github.com/CASTLE-ai/castle-ai/assets/23432780/90f3d03b-4abe-4d5b-9336-a5677cc77485">

7. 選擇 Add Server Video 中出現的影片 (Google Drive 根目錄上的 .mp4 & .mov & .avi 影片)，完成新增，目前只支援一個 video 的新增，多 video 可能會有 bug。



不要使用相同的cluster name 。
update_select_cluster_list
