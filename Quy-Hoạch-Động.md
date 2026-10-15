# 1. Dãy con tăng dài nhất
## Chỉ tìm độ dài dãy con tăng dài nhất
**Chuẩn bị**
- Tạo trước 1 vector 

**Các bước** 
- B1. Đưa giá trị đầu tiên vào vị trí đầu tiên của dãy 
- B2. Sử dụng ```lower_bound``` hoặc ```upper_bound``` tùy yêu cầu đề để tìm giá trị lớn hơn giá trị tìm kiếm để trám vào. 
  - **Note 1:** Vì có thể từ giá trị đang tìm kiếm về sau gắn với phần đầu có thể tạo ra dãy dài hơn 
  - **Note 2:** Nếu kết quả tìm ra ```end()``` thì sử dụng ```push_back()``` để đẩy ra sau
- B3. Tiến hành lấy size của vector để lấy kết quả

**Demo**
```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    ios_base::sync_with_stdio(0); cin.tie(0);

    long long n; cin >> n;
    long long a[n];
    for(long long i = 0; i < n; i++) cin >> a[i];

    vector<long long>lis;
    long long mxl = -1;

    for(long long i = 0; i < n; i++)
    {
        auto it = lower_bound(lis.begin(), lis.end(), a[i]);
        if(it == lis.end())
        {
            lis.push_back(a[i]);
            mxl = i;
        }
        else
        {
            *it = a[i];
        }
    }
    
    cout << lis.size() << endl;
    
    return 0;
}
```
## Tìm độ dài và liệt kê dãy con tăng dài nhất
**Chuẩn bị**
- Tạo 1 vector để vận hành
- Tạo 1 mảng lưu vị trí trong quá trình tìm dãy
- Tạo thêm 1 vector để trace kết quả ở cuối

**Các bước**
- B1. Đưa giá trị đầu tiên vào vị trí đầu tiên của dãy 
- B2. Sử dụng ```lower_bound``` hoặc ```upper_bound``` tùy yêu cầu đề để tìm giá trị lớn hơn giá trị tìm kiếm để trám vào. 
  - **Note 1:** Vì có thể từ giá trị đang tìm kiếm về sau gắn với phần đầu có thể tạo ra dãy dài hơn 
  - **Note 2:** Nếu kết quả tìm ra ```end()``` thì sử dụng ```push_back()``` để đẩy ra sau
- B3. Đánh dấu vị trí của các số để phục vụ cho việc tìm lại dãy 
  - **Note** đánh dấu bằng cách sử dụng vị trí trong vector vận hành, lưu chỉ số và mảng lưu vị trí
- B4. Trace ngược dãy để tìm các phần tử của dãy cần tìm 
  - **1.** Duyệt ngược cùng lúc 2 mảng là mảng chứa dãy số đề bài và mảng vị trí để tìm số lớn nhất nằm ở cuối dãy (tức ta sẽ tìm giá trị cuối cùng của dãy con) 
  - **2.** Tiến hành tiếp tục duyệt để tìm các giá trị nhỏ hơn (hoặc bằng tùy đề bài) giá trị bạn đang xét để nối dãy, lưu ý chỉ số vị trí phải nhỏ hơn chỉ số vị trí của số làm mốc 1 đơn vị
- B5. Reverse dãy để cho đúng thú tự và in kết quả

**Demo**
```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    ios_base::sync_with_stdio(0); cin.tie(0);

    long long n; cin >> n;
    long long a[n];
    for(long long i = 0; i < n; i++) cin >> a[i];

    vector<long long>lis;
    long long f[n];
    memset(f, -1, sizeof(f));
    // f = loca[i-th - 1]
    long long mxl = -1;

    for(long long i = 0; i < n; i++)
    {
        auto it = lower_bound(lis.begin(), lis.end(), a[i]);
        if(it == lis.end())
        {
            lis.push_back(a[i]);
            f[i] = lis.size();
            mxl = i;
        }
        else
        {
            *it = a[i];
            f[i] = it - lis.begin() + 1;
        }
    }

    vector<long long>kq;
    kq.push_back(a[mxl]);
    
    long long bk = mxl;

    for(long long i = mxl - 1; i >= 0; i--)
    {
        if(a[i] <= a[bk] && f[i] < f[bk])
        {
            bk = i;
            kq.push_back(a[i]);
        }
    }
    
    reverse(kq.begin(), kq.end());
    cout << kq.size() << endl;
    for(auto &x : kq) cout << x << " ";

    return 0;
}
```
# 2. Dãy con có tổng bằng S

**Chuẩn bị**
- Mảng có độ dài bằng S + 1

**Các bước**
- B1. Duyệt trên mảng lần lượt các giá trị đề bài cho theo chiều ngược 
  - **Xuất phát:** Từ S - x (x là 1 giá trị của đề bài đang được dùng để duyệt) 
  - **Kết thúc:** 0
- B2. Tại mỗi lượt duyệt thì kiểm tra tại đó thì trên mảng có giá trị là gì và đánh dấu lại 
  - **Bằng 0**: Bỏ qua 
  - **Lớn hơn 0**: Chia ra 2 TH 
  - **TH1:** Nếu n + x = 0 (n là vị trí hiện tại đang duyệt, x là 1 giá trị của đề bài đang dùng để duyệt) thì điền vào vị trí n + x là giá trị hoặc vị trí của x trong đề bài vào 
  - **TH2:** Nếu n + x > 0 thì bỏ qua 
- B3. Duyệt ngược mảng từ S để lấy dãy con cần tìm 
  - Duyệt từ S về 0, không phải duyệt tuần tự mà tại vị trí S ta sẽ nhảy từ S sang S - m (với m là giá trị tại vị trí S trong mảng hoặc giá trị của số trong đề bài tại vị trí được ghi trong mảng tại vị trí S đang duyệt), tiến hành lặp lại đến khi về 0, trong quá trình lưu lại tất cả các giá trị tại mỗi lượt đi qua.
- B4. Reverse mảng kết quả, tìm lại giá trị tương ứng trong dãy số của đề bài nếu mảng kết quả đang lưu chỉ số và in ra kết quả 
 
**Demo**
```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    ios_base::sync_with_stdio(0); cin.tie(0);

    long long n, s; cin >> n >> s;
    long long a[n];
    for(long long i = 0; i < n; i++) cin >> a[i];

    long long dp[s + 1];
    memset(dp, 0, sizeof(dp));

    dp[0] = 1;
    long long mx = 0;
    for(long long i = 0; i < n; i++)
    {
        for(long long j = min(mx, s - a[i]); j >= 0; j--)
        {
            if(dp[j] > 0 && dp[j + a[i]] == 0) dp[j + a[i]] = a[i], mx = max(mx, j + a[i]);
            if(j + a[i] == s)
            {
                vector<long long>kq;
                while(s > 0)
                {
                    kq.push_back(dp[s]);
                    s -= dp[s];
                }
                reverse(kq.begin(), kq.end());
                for(auto &x : kq) cout << x << " ";
                return 0;
            }
        }
    }

    return 0;
}
```
# 3. Dãy con chung dài nhất

**Chuẩn bị**
- Mảng 2 chiều, mỗi chiều tương ứng với mỗi hàng dữ liệu nhập vào

**Các bước**
- B1. Sử dụng 2 vòng lặp để tìm các kí tự giống nhau trong dữ liệu đề bài
- B2. Mỗi lần duyệt như vậy kiểm tra nếu trùng nhau thì lấy giá trị của ký tự trước đó (vd: vòng lặp chỉ số i, j thì lấy từ ```f[i - 1][j - 1]```) và cộng thêm 1 rồi lưu vào vị trí hiện tại. Nếu không giống thì giá trị điền vào sẽ bằng ```max(f[i][j - 1], f[i - 1][j])```. (Với f là mảng 2 chiều)
- B3. Trace back từ giá trị cuối cùng của mảng 2 chiều tới vị trí đầu tiên 
  - **1.** Tiến hành kiểm tra lấy giá trị ở tận cùng của f tức độ dài thỏa mãn
  - **2.** Tiến hành lùi dần về sau để tìm, nếu giá trị đề bài cung cấp ở i, j giống nhau thì lấy (đánh dấu lại bằng 1 mảng so với giá trị của 1 trong 2 dữ liệu đề bài cấp) và giảm biến lưu độ dài thỏa mãn, nếu không tiến hành lùi i nếu ```f[i-1][j]``` = ```f[i][j]``` còn không thì lùi j 
  - **3.** Dựa vào dữ liệu đánh dấu tiến hành in ra 

**Demo**
```cpp
#include<bits/stdc++.h>
using namespace std;

int main()
{
    ios_base::sync_with_stdio(0); cin.tie(0);

    string s1, s2; getline(cin, s1);
    s2 = s1; reverse(s2.begin(), s2.end());
    long long n = s1.size();
    long long f[n + 1][n + 1];  
    memset(f, 0, sizeof(f));
    s1 = "0" + s1;
    s2 = "0" + s2;
    

    for(long long i = 1; i <= n; i++)
    {
        for(long long j = 1; j <= n; j++)
        {
            if(s1[i] == s2[j])
            {
                f[i][j] = f[i - 1][j - 1] + 1;
            }
            else 
            {
                f[i][j] = max(f[i - 1][j], f[i][j - 1]);
            }
        }
    }

    long long i = n, j = n;
    long long ans[n + 1];
    memset(ans, 0, sizeof(ans));

    while(i > 0 && j > 0)
    {
        if(s1[i] == s2[j])
        {
            ans[i] = 1;
            i--; j--;
        }
        else
        {
            if(f[i - 1][j] == f[i][j]) i--;
            else j--;
        }
    }

    cout << n - f[n][n] << endl;
    for(long long i = 1; i <= n; i++)
    {
        if(ans[i] == 0) cout << s1[i] << " ";
    }

    return 0;
}
```
