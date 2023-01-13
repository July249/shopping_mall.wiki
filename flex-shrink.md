## flex-shrink

flex-shrink 속성을 이용하기 위해서는 우선 해당 요소의 display 속성이 flex 여야 한다.

별도의 flex-shrink 속성 정의를 진행하지 않으면 기본값인 1로 설정된다.

flex-shrink: 1;은 해당 요소의 길이가 viewport width에 따라 또는 양 옆의 요소들에 의해 밀리거나 줄어드는 현상이 발생한다.

flex-shrink: 0;은 해당 요소의 길이를 보장해준다.