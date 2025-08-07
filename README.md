# BE09th-finalPRFE

# Paging Component

react-js-pagination을 기반으로 한 페이징 컴포넌트입니다.

## 설치

```bash
npm install react-js-pagination
```

## 사용법

### 기본 사용법

```tsx
import Paging from "@/components/paging";

const MyComponent = () => {
  const [currentPage, setCurrentPage] = useState(1);
  const totalItems = 100;
  const itemsPerPage = 10;

  const handlePageChange = (pageNumber: number) => {
    setCurrentPage(pageNumber);
    // 페이지 변경 시 필요한 로직 추가
  };

  return (
    <div>
      {/* 아이템 목록 */}
      <div>
        {/* 현재 페이지의 아이템들 표시 */}
      </div>

      {/* 페이징 컴포넌트 */}
      <Paging
        currentPage={currentPage}
        totalItems={totalItems}
        itemsPerPage={itemsPerPage}
        onPageChange={handlePageChange}
      />
    </div>
  );
};
```

### Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `currentPage` | `number` | ✅ | - | 현재 페이지 번호 |
| `totalItems` | `number` | ✅ | - | 전체 아이템 개수 |
| `itemsPerPage` | `number` | ❌ | `10` | 페이지당 아이템 개수 |
| `onPageChange` | `(pageNumber: number) => void` | ✅ | - | 페이지 변경 시 호출되는 콜백 |
| `className` | `string` | ❌ | `""` | 추가 CSS 클래스 |

### 기능

- **페이지당 10개 아이템**: 기본적으로 페이지당 10개의 아이템을 표시
- **5개 페이지 번호 표시**: 한 번에 5개의 페이지 번호를 보여줌
- **네비게이션 버튼**: 이전/다음 페이지 버튼
- **처음/마지막 버튼**: 첫 페이지와 마지막 페이지로 이동하는 버튼
- **반응형 디자인**: Tailwind CSS를 사용한 모던한 디자인
- **접근성**: 키보드 네비게이션 지원

### 스타일링

컴포넌트는 Tailwind CSS 클래스를 사용하여 스타일링되어 있습니다:

- **활성 페이지**: 파란색 배경 (`bg-blue-500`)
- **비활성 페이지**: 회색 텍스트 (`text-gray-600`)
- **호버 효과**: 부드러운 전환 애니메이션
- **비활성화된 버튼**: 회색으로 표시되고 클릭 불가

### 예시

```tsx
// 95개 아이템을 10개씩 나누어 표시
const totalItems = 95;
const itemsPerPage = 10;

// 결과: 10페이지 (마지막 페이지는 5개 아이템)
// 페이지 번호: 1, 2, 3, 4, 5 (처음에 표시)
// 페이지 번호: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 (전체)
```

### 데모

`demo.tsx` 파일에서 실제 사용 예시를 확인할 수 있습니다.

```tsx
import PagingDemo from "@/components/paging/demo";

// 데모 페이지에서 사용
<PagingDemo />
```
