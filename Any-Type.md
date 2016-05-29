# Classes #

### Any ###

The class util::any describes a type-safe container for single values of any type. 

This is a polymorphic wrapper capable of holding any type. The implementation of any is from boost.

In particular, this is useful when you want to store a heterogeneous collection, such as vector<Any>.

```
any a = std::string("string");
any b = 3;
any c = 5.6;
    
vector<any> vec;
vec.push_back(a);
vec.push_back(b);
vec.push_back(c);
    
for (auto it = vec.begin(); it != vec.end(); ++it)
{
   printLine(*it);
}
```