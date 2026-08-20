## Lỗi sai & Hiện tượng
- Cấu hình hiện tại:
TokenTextSplitter splitter = new TokenTextSplitter(100, 0, 1, 1000, true);
  - Sai ở 2 tham số đầu tiên:
    + 100: chunkSize quá nhỏ → tài liệu bị chia thành rất nhiều chunk, dễ làm mất ngữ cảnh của một quy trình.
    + 0: overlap = 0 → không có phần nội dung chồng lấn giữa hai chunk.
- Khi truy vấn vector: "Nếu thiết bị bị sọc màn hình sau 7 ngày mua thì được đổi mới hay sửa chữa?"
  - một chunk riêng lẻ có thể không chứa đủ điều kiện + thời gian + tình trạng + chính sách xử lý

→ embedding không đại diện đầy đủ cho ý nghĩa của quy trình → Cosine Similarity có thể tìm sai chunk → LLM nhận Context không đầy đủ → trả lời sai hoặc nói tài liệu không đề cập.
## Giải pháp cấu hình Chunking tối ưu
- Với tài liệu CRM Guideline khoảng 10.000 từ, có thể sử dụng:
chunkSize = 800
overlap = 200
- Tức:
TokenTextSplitter splitter = new TokenTextSplitter(800, 200, 5, 10000, true);
## Mã nguồn Java đề xuất sau khi refactor
```
java
@Service
public class DocumentIngestionService {

    private final VectorStore vectorStore;

    public DocumentIngestionService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    public void ingest(Resource resource) {

        // 1. Đọc tài liệu Markdown
        MarkdownDocumentReader reader =
                new MarkdownDocumentReader(resource);

        List<Document> rawDocs = reader.read();

        // 2. Chia tài liệu thành các chunk có overlap
        //
        // chunkSize = 800 tokens
        // overlap   = 200 tokens
        //
        // Các tham số còn lại giữ nguyên theo cấu hình Spring AI
        // đang sử dụng.
        TokenTextSplitter splitter =
                new TokenTextSplitter(
                        800,
                        200,
                        5,
                        10000,
                        true
                );

        List<Document> splitDocs =
                splitter.apply(rawDocs);

        // 3. Lưu các chunk vào Vector Store
        vectorStore.accept(splitDocs);
    }
}
```