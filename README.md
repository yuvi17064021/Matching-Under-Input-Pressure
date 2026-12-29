# Matching Under Input Pressure

Implement `match_feed(feed)`, which matches a large feed of buy and sell orders at one **price level**. The feed arrives as a `std::string` (the online version reads it from stdin). The time budget is set so that heavyweight per-line parsing does not finish.

With a feed this large, parsing can cost more than the matching. `std::cin >>` with synchronized stdio, or a fresh `std::istringstream` per line, is slow.

## Problem Statement

The signature is:

```cpp
std::tuple<long long, long long, long long> match_feed(const std::string& feed);
```

`feed` is a sequence of newline-separated lines, each exactly `B <id> <qty>` or `S <id> <qty>` (single spaces, no leading zeros, ids and quantities positive integers; ids may repeat; the final line may or may not end with `\n`; the feed may be empty).

All orders are at one price level. Maintain a FIFO queue of resting buys and a FIFO queue of resting sells. An incoming `B` order fills against resting sells from the front of the sell queue; an incoming `S` fills against resting buys from the front of the buy queue. Each matching step consumes `min(incoming remaining, front resting remaining)` and counts as one fill. Whatever remains of the incoming order rests at the back of its own queue.

Return `(fill_count, total_qty, checksum)` where `total_qty` is the summed fill quantities and `checksum` starts at `0` and folds every fill in order:

```cpp
checksum = (checksum * 1000003 + buy_id * 8191 + sell_id * 127 + fill_qty) % 1000000007;
```

## Examples

```cpp
match_feed("B 1 5\nS 2 3\nS 3 4\n")
// (2, 5, 448033862)  (S 2 fills 3 against B 1; S 3 fills B 1's remaining 2 and rests 2)

match_feed("S 10 4\nS 11 6\nB 12 8\nB 13 5\n")
// (3, 10, 393336183)  (B 12 sweeps S 10 and part of S 11; B 13 takes S 11's remaining 2 and rests 3)
```

## Constraints

- The hidden performance feed has 2.5 million lines and is about 32 MB. Ids are below 10⁶, quantities at most 10³; `long long` arithmetic never overflows in the checksum recurrence.
- The intended solution parses the buffer in a single pass with `std::from_chars` (or hand-rolled digit loops) and runs in well under a tenth of the time budget. Splitting into per-line strings and streaming through `std::istringstream` still passes, with little margin. Anything heavier per line (constructing regexes, `std::stoll` on fresh substrings for every field plus a regex match) blows the budget.
- Matching itself is O(1) amortized per line if you use two deques; if your submission is slow, profile the parsing before the matching.

## Solution (C++)

```cpp
#include <charconv>
#include <cstddef>
#include <deque>
#include <string>
#include <tuple>
#include <utility>
using namespace std;

tuple<char, long long, long long, string_view> Convert_feed(string_view& feed) {
    char side = feed[0];
    long long i = 2;
    long long id=0;
    while(i < feed.size() && feed[i]>='0' && feed[i]<='9'){
        id=id*10+(feed[i]-'0');
        i++;
    }
    i++;
    long long qty=0;
    while(i < feed.size() && feed[i]>='0' && feed[i]<='9'){
        qty=qty*10+(feed[i]-'0');
        i++;
    }
    i++;
    string_view remaining_feed = "";
    if (i<feed.size())
        remaining_feed=feed.substr(i);
    return {side, id, qty, remaining_feed};
}
// need a deque for bid and ask both seperate. which has {id and qty}

tuple<long long, long long, long long> match_feed(const string& feed) {
    // Your code here
    long long checksum=0, fill_count=0, total_qty=0;
    deque<pair<long long, long long>> bid;
    deque<pair<long long, long long>> ask;

    long long n= feed.size();
    string_view remaining_feed=feed;
    while(remaining_feed!=""){
        auto [side, id, qty, r_feed] = Convert_feed(remaining_feed);
        remaining_feed=r_feed;
        if(side=='B'){
            while(!ask.empty() && qty){
                long long match_qty = min(ask.front().second,qty);
                fill_count++;
                total_qty+=match_qty;
                long long s_id=ask.front().first;
                checksum = (checksum * 1000003 + id * 8191 + s_id * 127 + match_qty) % 1000000007;
                if(match_qty<ask.front().second){
                    auto [new_id, new_qty] = ask.front();
                    new_qty-=match_qty;
                    ask.pop_front();
                    ask.push_front({new_id, new_qty});
                }
                else
                    ask.pop_front();
                qty-=match_qty;
            }
            if(qty>0)
                bid.push_back({id, qty});
        }
        else if(side=='S'){
            while(!bid.empty() && qty){
                long long match_qty = min(bid.front().second,qty);
                fill_count++;
                total_qty+=match_qty;
                long long b_id=bid.front().first;
                checksum = (checksum * 1000003 + b_id * 8191 + id * 127 + match_qty) % 1000000007;
                if(match_qty<bid.front().second){
                    auto [new_id, new_qty] = bid.front();
                    new_qty-=match_qty;
                    bid.pop_front();
                    bid.push_front({new_id, new_qty});
                }
                else
                    bid.pop_front();
                qty-=match_qty;
            }
            if(qty>0)
                ask.push_back({id, qty});
        }
    }
    return {fill_count, total_qty, checksum};

}
```
