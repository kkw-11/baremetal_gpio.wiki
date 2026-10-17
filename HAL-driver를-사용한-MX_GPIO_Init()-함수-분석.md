```
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0}; //HAL이 정의해둔 구조체 타입. Pin, Mode, Pull, Speed 등 설정을 구조체로 묶어서 정
  /* USER CODE BEGIN MX_GPIO_Init_1 */

  /* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOH_CLK_ENABLE(); //전력 효율을 위해 포트 사용전 클럭 켜는 함수 
  __HAL_RCC_GPIOA_CLK_ENABLE();
  __HAL_RCC_GPIOB_CLK_ENABLE();
  __HAL_RCC_GPIOC_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5|GPIO_PIN_6|GPIO_PIN_7|GPIO_PIN_8
                          |GPIO_PIN_9|GPIO_PIN_10, GPIO_PIN_RESET);

  //출력핀 초기 레벨 설정 코드 
  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOB, GPIO_PIN_10|GPIO_PIN_3|GPIO_PIN_4|GPIO_PIN_5
                          |GPIO_PIN_6, GPIO_PIN_RESET);

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_7, GPIO_PIN_RESET);

  /*Configure GPIO pins : PA5 PA6 PA7 PA8
                           PA9 PA10 */
 // GPIO 핀 설정 : PA5 PA6 PA7 PA8 PA9 PA10
  GPIO_InitStruct.Pin = GPIO_PIN_5|GPIO_PIN_6|GPIO_PIN_7|GPIO_PIN_8
                          |GPIO_PIN_9|GPIO_PIN_10;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct); //함수가 호출될 때 설정되는

  /*Configure GPIO pins : PB10 PB3 PB4 PB5
                           PB6 */
 // 구조체 변수 재사용. Pin만 바꾸고 나머지 동일하게 다시 지정 
  GPIO_InitStruct.Pin = GPIO_PIN_10|GPIO_PIN_3|GPIO_PIN_4|GPIO_PIN_5
                          |GPIO_PIN_6;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP; //푸시풀 출력 
  GPIO_InitStruct.Pull = GPIO_NOPULL; //풀업/풀다운 없음 
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW; //저속
  HAL_GPIO_Init(GPIOB, &GPIO_InitStruct);력 //포트 B에 적용 

  /*Configure GPIO pin : PC7 */
  GPIO_InitStruct.Pin = GPIO_PIN_7;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP; //푸시풀 출
  GPIO_InitStruct.Pull = GPIO_NOPULL; // 푸렁ㅂ/풀다운 없음
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW; // 저속 설정 
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct); // 포트 C에 적용 

  /* USER CODE BEGIN MX_GPIO_Init_2 */

  /* USER CODE END MX_GPIO_Init_2 */
}
```