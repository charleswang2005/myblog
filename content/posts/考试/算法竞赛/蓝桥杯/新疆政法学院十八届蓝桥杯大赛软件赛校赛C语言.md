---
draft: false
series: 未分类
date: 2026-12-12T21:50:59+08:00
lastmod: 2026-12-17T18:45:35+08:00
title: 新疆政法学院十八届蓝桥杯大赛软件赛校赛C语言
---
# [A、下一次生日](https://www.lanqiao.cn/problems/19848/learning/?page=1&first_category_id=1&status=2)
```C++
#include <iostream>
using namespace std;
int main()
{
  for(int i=2025;;i++)
  {
    if((i%400==0)||(i%4==0&&i%100!=0))
    {
      cout<<i;return 0;
    }
  }
  return 0;
}
```
# [B、修改编码文件](https://www.lanqiao.cn/problems/20679/learning/?page=1&first_category_id=1&status=2)
```C++
#include <iostream>
using namespace std;
int main()
{
  string s;
  cin>>s;
  for(int i=0;s[i];i++)
  {
    if(s[i]-'0'>=0&&s[i]-'0'<=9)
    {
      cout<<"Q";
    }
    else
    {
      cout<<"L";
    }
  }
  return 0;
}
```
# [C、蚀光之刃](https://www.lanqiao.cn/problems/21027/learning/?page=1&first_category_id=1&status=2)
```C++
#include <iostream>
using namespace std;
int main()
{
  int a,b,c,d;
  cin>>a>>b>>c>>d;
  int ans=0;
  while(c-a>=0&&d-b>=0)
  {
    c-=a;
    d-=b;
    ans++;
  }
  cout<<ans;
  return 0;
}
```
# [D、气球改色](https://www.lanqiao.cn/problems/21731/learning/?page=1&first_category_id=1&status=3&name=%E6%B0%94%E7%90%83)
```C++
#include <iostream>
using namespace std;
int a[15];
int main()
{
  int n,md=0;
  cin>>n;
  int sum=n;
  while(n--)
  {
    int x;
    cin>>x;
    a[x]++;
  }
  for(int i=1;i<=9;i++)
  {
    if(a[i]>=md)
    {
      md=a[i];
    }
  }
  cout<<sum-md;
  return 0;
}
```
# [E、加工等级之和](https://www.lanqiao.cn/problems/21026/learning/?page=1&first_category_id=1&status=1&name=%E5%8A%A0%E5%B7%A5)
```C++
#include <iostream>
using namespace std;
int a[100010],b[10005];
int main()
{
  int n;
  cin>>n;
  int ma=0;
  for(int i=1;i<=n;i++)
  {
    int x;
    cin>>x;
    b[i]=x;
    if(x>=ma)
    {
      ma=x;
    }
    a[x]++;
  }
  int sum=0;
  for(int i=1;i<=n;i++)
  {
    if(a[b[i]-1]==0)
    {
      sum+=b[i];
    }
  }
  cout<<sum;
  return 0;
}
```
# [F、讲义补印](https://www.lanqiao.cn/problems/21755/learning/?page=1&first_category_id=1&status=1&name=%E8%AE%B2%E4%B9%89)
```C++
#include <iostream>
using namespace std;

int main()
{
    long long n, l, r;
    cin >> n >> l >> r;

    long long ans1 = 0, ans2 = 0;

    if (l % 2 == 0 && r % 2 != 0)
    {
        ans1 = (r - l) / 2 + 2;
        ans2 = (r == n) ? 1 : 2;
    }
    else if (l % 2 == 0 && r % 2 == 0)
    {
        ans1 = (r - l) / 2 + 1;
        ans2 = 1;
    }
    else if (l % 2 != 0 && r % 2 == 0)
    {
        ans1 = (r - l) / 2 + 1;
        ans2 = 0;
    }
    else
    {
        ans1 = (r - l) / 2 + 1;
        ans2 = (r == n) ? 0 : 1;
    }

    cout << ans1 << ' ' << ans2;
    return 0;
}
```
G、