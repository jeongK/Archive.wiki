#### UIActivityIndicatorView 사용시 주의점
- UITableViewCell에서 UIActivityIndicatorView를 사용할 경우
- UITableView에서 reloadData등에 의해서 dequeueReusableCellWithIdentifier에 의해 Cell이 reuse될 경우
- Cell안의 모든 animation은 종료가 발생된다. (UIActivityIndicatorView의 애니메이션 효과도 종료)
- 이 경우를 방지하기 위해 UITableViewCell의 prepareForReuse에서 reuse될 경우 애니메이션등을 다시 동작하도록한다.