# Easy_CrackMe

## 1. **Solution**
- Khảo sát `WinMain` là hàm chính trong các ứng dụng Windows GUI. Hàm `WinMain` chỉ gọi duy nhất hàm `DialogBoxParamA` để tạo ra một hộp thoại.

```c
int __stdcall WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nShowCmd)
{
  DialogBoxParamA(
    hInstance,
    lpTemplateName: (LPCSTR)0x65,
    hWndParent: nullptr,
    lpDialogFunc: DialogFunc,
    dwInitParam: 0);
  return 0;
}
```

- Ý nghĩa các tham số của hàm `DialogBoxParamA`:
  - Con trỏ hàm callback `DialogFunc` (DLGPROC) vào tham số `lpDialogFunc`. Windows sẽ tự động gọi hàm này mỗi khi có sự kiện (vẽ lại cửa sổ, nhấn phím, click chuột...) gửi đến hộp thoại. Trong trường hợp này là nút bấm `??` trong ứng dụng.
![alt text](../images/Reversingkr/Easy_CrackMe/Easy_CrackMe1.png)
  
  - `hInstance:` là handle định danh cho module .exe hiện tại trong bộ nhớ, giúp Windows tìm tài nguyên giao diện (Dialog template) trong chính tệp này.
  - `hWndParent:` thông báo không có cửa sổ cha (nullptr), vì hộp thoại này chính là cửa sổ gốc của chương trình.
  - Truyền một macro `MAKEINTRESOURCEA(101)` hay `(LPCSTR)0x65` vào tham số `lpTemplateName`. Trong Win32 API, nếu 16 bit cao của tham số con trỏ bằng 0, hệ thống sẽ hiểu đó là *Resource ID* nằm trong mục Dialog của section *.rsrc*.
    > The dialog box template. This parameter is either the pointer to a null-terminated character string that specifies the name of the dialog box template or an integer value that specifies the resource identifier of the dialog box template. If the parameter specifies a `resource identifier`, its high-order word must be zero and its low-order word must contain the identifier. You can use the `MAKEINTRESOURCE` macro to create this value.

- Khảo sát hàm callback `DialogFunc`:
  - `hDlg`: đối số được truyền vào là **0x0111** (WM_COMMAND). Đây là handle giúp xử lý 
  - `a2 == 273`: đối số được truyền vào là **0x0111** (WM_COMMAND). Đây thông điệp gửi tới hộp thoại khi người dùng tương tác với một control (bấm nút, chọn menu...).  
  - `(unsigned __int16)a3`: lấy Control ID (mã định danh của control vừa phát sự kiện).
    - `0x0002 (IDCANCEL)`: ID mặc định của Windows dành cho nút *Cancel*, phím *Esc*, hoặc nút *X* đóng cửa sổ. Kích hoạt `EndDialog(hDlg, 2)` để đóng hộp thoại.
    - `0x03E9 (Custom ID)`: ID tùy chỉnh của nút `??` trên giao diện (ID các control tự tạo thường bắt đầu từ 1000–1001). Kích hoạt hàm `sub_401080(hDlg)`.
```c

INT_PTR __stdcall DialogFunc(HWND hDlg, UINT a2, WPARAM a3, LPARAM a4)
{
  if ( a2 != 273 )
    return 0;
  if ( (unsigned __int16)a3 == 2 )
  {
    EndDialog(hDlg, nResult: 2);
    return 1;
  }
  else if ( (unsigned __int16)a3 == 1001 )
  {
    sub_401080(hDlg);
    return 1;
  }
  else
  {
    return 0;
  }
}
```

- Khảo sát hàm `sub_401080`: Hàm sẽ nhận chuỗi được nhập từ Box và dùng mệnh đề `if` để so sánh. Sau khi xem xét, ta lần lượt tìm được các ký tự cần nhập vào Box:
  - `String[0] == 69` → `E`
  - `String[1] == 97` → `a`
  - `strncmp(&String[2], Str2, 2u) == 0` → `5y`
  - `strcmp(&String[4], aR3versing) == 0` → `R3versing`
- Khi nhập đúng chuỗi `Ea5yR3versing`, chương trình sẽ hiển thị thông báo `Congratulation !!` và kết thúc hộp thoại.

```c
int __cdecl sub_401080(HWND hDlg)
{
  CHAR String[97]; // [esp+4h] [ebp-64h] BYREF Ea5yR3versing
  __int16 v3; // [esp+65h] [ebp-3h]
  char v4; // [esp+67h] [ebp-1h]

  memset(String, 0, sizeof(String));
  v3 = 0;
  v4 = 0;
  GetDlgItemTextA(hDlg, nIDDlgItem: 1000, lpString: String, cchMax: 100);
  if ( String[1] != 97                          // a
    || strncmp(Str1: &String[2], Str2: Str2, MaxCount: 2u) != 0// 5y
    || strcmp(&String[4], aR3versing) != 0      // R3versing
    || String[0] != 69 )                        // E
  {
    return MessageBoxA(hWnd: hDlg, lpText: aIncorrectPassw, lpCaption: Caption, uType: 0x10u);
  }
  MessageBoxA(hWnd: hDlg, lpText: Text, lpCaption: Caption, uType: 0x40u);// Caption: EasyCrackMe; Text: Congratulation !!
  return EndDialog(hDlg, nResult: 0);
}
```

- Kết quả:
![alt text](../images/Reversingkr/Easy_CrackMe/Easy_CrackMe2.png)