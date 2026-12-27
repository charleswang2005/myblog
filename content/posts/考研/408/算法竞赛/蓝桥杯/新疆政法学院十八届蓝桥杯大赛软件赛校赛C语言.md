---
draft: false
series: 未分类
date: 2026-12-12T21:50:59+08:00
lastmod: 2026-12-27T12:49:51+08:00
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
# [G、圆上移动【算法赛】](https://www.lanqiao.cn/problems/21341/learning/?page=1&first_category_id=1&name=%E5%9C%86%E4%B8%8A)
```C++
#include <iostream>
using namespace std;
int a[100005];
int main()
{
  int n,m,x;
  int ans=0;
  cin>>n>>m>>x;
  x%=m;
  while(n--)
  {
    int a;
    cin>>a;
    if(a!=0)
    {
      x=((x+a)%m+m)%m;
    }
    if(x==0) ans++;
  }
  cout<<ans;
  return 0;
}
```
# [H、新生保护计划](https://www.lanqiao.cn/problems/21732/learning/?page=1&first_category_id=1&name=%E6%96%B0%E7%94%9F%E4%BF%9D%E6%8A%A4)
```C++
#include <bits/stdc++.h>
using namespace std;
int main()
{
  int n;
  cin>>n;
  int sum=0;
  while(n>0)
  {
    string s=to_string(n);
    int total=0;
    for(int i=0;s[i];i++)
    {
      total+=s[i]-'0';
    }

    n-=total;
    sum++;
  }
  cout<<sum;
  return 0;
}
```