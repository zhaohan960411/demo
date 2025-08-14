<template>
	<view class="comBox">
		<!-- 心电图标题区域 -->
		<view class="titleBox">
			心电图
			<!-- 右上角笔记图标 -->
			<view class="iconCss">
				<image @click="$emit('toNotes', '04')" class="primag" src="@/static/jobImg/jthIcon.png" mode=""></image>
			</view>
		</view>
		<!-- 心电图表区域(预留) -->
		<view class="valueBox"></view>
		<!-- 完成天数统计文本 -->
		<view class="textBox ColorFFF">近三十天累计完成 {{ compleNum }} 天</view>
		<!-- 七天完成状态显示 -->
		<view class="valueTitle">
			<view class="valueData" v-for="(item, index) in taskArr" :key="index">
				<!-- 已完成状态显示对勾图标 -->
				<u-icon v-if="item.state" name="checkmark-circle-fill" size="42rpx" color="#fff"></u-icon>
				<!-- 未完成状态显示星期几 -->
				<view v-else class="itemValue BgFFF">{{ item.weekDay }}</view>
			</view>
		</view>
		<!-- 底部按钮区域 -->
		<view class="buttonBox">
			<view class="buttonCss buttonCssT" @click="handleGuideClick">使用指导</view>
			<view class="buttonCss" @click="handleConfirm">知道了</view>
		</view>
		<!-- 使用指导弹窗 -->
		<uv-popup :round="10" mode="center" ref="showPopupRef" @close="handleCloseShow">
			<view class="valueiCss">
				<view class="titleCss">使用指导</view>
				1.将手臂平放在桌面或大腿上，打开手表心电图 APP，用手指按住手表侧面电极，启动测量。
				<br />
				2.测量过程中，请保持静止，呼吸均匀平稳不要说话。
				<br />
				3.皮肤过于干燥，可能影响测量，请用少量水湿润手指,增强导电效果。
				<br />
				4.测量完成后，返回手机心电图软件首页查询测量记录。
				<br />
				说明:为保证心电图准确，请在手表心电图App 中正确设置左右手佩戴方式，并保持手表与手腕舒适贴合。
			</view>
		</uv-popup>
	</view>
</template>

<script>
import { ref, reactive, onMounted, defineComponent, defineEmits, defineExpose } from 'vue'
import { getTblEcgRecord } from '@/api/healthHome'

export default defineComponent({
	name: 'tCom04',
	
	// 定义组件事件
	emits: ['toNotes', 'confirm'],
	
	setup(props, { emit, expose }) {
		// ===== 响应式数据定义 =====
		
		// 弹窗引用
		const showPopupRef = ref(null)
		
		// 星期数组 - 用于显示中文星期几
		const titleArr = ref(['一', '二', '三', '四', '五', '六', '日'])
		
		// 完成天数统计
		const compleNum = ref(0)
		
		// 任务数组 - 存储七天的完成状态数据
		const taskArr = ref([])
		
		// ===== 方法定义 =====
		
		/**
		 * 显示使用指导弹窗
		 */
		const handleGuideClick = () => {
			if (showPopupRef.value) {
				showPopupRef.value.open()
			}
		}
		
		/**
		 * 关闭使用指导弹窗
		 */
		const handleCloseShow = () => {
			if (showPopupRef.value) {
				showPopupRef.value.close()
			}
		}
		
		/**
		 * 初始化心电图数据
		 * @param {Array} arr - 七天日期数组，每个元素包含date和weekDay字段
		 * @description 根据传入的日期范围获取心电图完成记录，并更新UI显示状态
		 */
		const init = async (arr) => {
			try {
				// 获取用户ID
				const userInfo = uni.getStorageSync('userInfo')
				const userId = userInfo?.userId
				
				if (!userId) {
					console.warn('用户信息获取失败')
					return
				}
				
				// 构建请求参数 - 使用数组首尾日期作为查询范围
				const params = {
					startTime: arr[0]?.date,
					endTime: arr[6]?.date,
					userId
				}
				
				// 调用API获取心电图记录
				const res = await getTblEcgRecord(params)
				
				if (res.code === 200) {
					// 更新完成天数
					compleNum.value = res.data.compleNum || 0
					
					// 处理七天数据，标记每天的完成状态
					taskArr.value = arr.map((item) => {
						// 查找当天是否有完成记录
						const completedRecord = res.data.compleDay?.find((el) => {
							const recordDate = el.substring(0, 10)
							return item.date === recordDate
						})
						
						// 返回包含完成状态的数据对象
						if (completedRecord) {
							return {
								state: true,        // 已完成
								...item,           // 原始日期数据
								...completedRecord // 完成记录数据
							}
						} else {
							return {
								state: false,      // 未完成
								...item           // 原始日期数据
							}
						}
					})
				}
			} catch (error) {
				console.error('获取心电图数据失败:', error)
				// 可以在这里添加错误提示逻辑
			}
		}
		
		/**
		 * 确认按钮点击处理
		 * @description 向父组件发送确认事件
		 */
		const handleConfirm = () => {
			emit('confirm')
		}
		
		// ===== 生命周期 =====
		
		onMounted(() => {
			// 组件挂载后的初始化逻辑可以在这里添加
		})
		
		// ===== 暴露给父组件的方法 =====
		
		// 将init方法暴露给父组件调用
		expose({
			init
		})
		
		// ===== 返回模板需要的数据和方法 =====
		
		return {
			// 响应式数据
			showPopupRef,
			titleArr,
			compleNum,
			taskArr,
			
			// 方法
			handleGuideClick,
			handleCloseShow,
			init,
			handleConfirm
		}
	}
})
</script>

<style scoped lang="scss">
.ColorFFF {
	color: #fff !important;
}
.BgFFF {
	background-color: rgba(255, 255, 255, 1);
	color: #999;
}
.valueiCss {
	width: 600rpx;
	padding: 30rpx;
	.titleCss {
		text-align: center;
		font-size: 32rpx;
		font-weight: 600;
		margin-bottom: 30rpx;
	}
}
.comBox {
	position: relative;
	width: 90vw;
	min-height: 1100rpx;
	padding: 24rpx 20rpx;
	//background-image: url('../../../static/jobImg/04pg.png');
	background-image: linear-gradient(rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.25)), url('../../../static/jobImg/04pg.png');
	background-size: 100%;
	//background-color:;
	border-radius: 40rpx;
	.titleBox {
		text-align: center;
		font-size: 30rpx;
		color: #0e1319;
		font-weight: 600;
		position: relative;
		.iconCss {
			position: absolute;
			right: 10rpx;
			top: 50%;
			transform: translateY(-50%);
			width: 50rpx;
			height: 50rpx;
		}
		.primag {
			width: 100%;
			height: 100%;
		}
	}
}
.valueBox {
	//border-collapse: collapse; /* 合并边框，避免重叠 */
	height: 600rpx;
	padding: 30rpx 10rpx;
}
.buttonBox {
	position: absolute;
	left: 30rpx;
	right: 30rpx;
	bottom: 60rpx;
	.buttonCss {
		letter-spacing: 2rpx; /* 字母间距增加 1px */ //background-color: #0a84ff;
		color: #fff;
		text-align: center;
		margin: 0 auto;
		padding: 8rpx 0;
		border-radius: 30rpx;
		font-size: 30rpx;
	}
	.buttonCssT {
		margin-bottom: 20rpx;
		background-color: rgba(255, 255, 255, 0.2);
		padding: 10rpx 0;
		width: 90%;
		text-align: center;
	}
}
.textBox {
	margin-bottom: 20rpx;
	font-size: 30rpx;
}

.valueTitle {
	margin-bottom: 20rpx;
	width: 100%;
	display: flex;
	align-items: center;
	justify-content: space-between;
	.valueData {
		width: 15%;
		display: flex;
		justify-content: center;
		align-items: center;
		height: 50rpx;
		.itemValue {
			border: 2rpx solid #fff;
			border-radius: 50%;
			width: 40rpx;
			line-height: 40rpx;
			text-align: center;
			height: 40rpx;
			font-size: 24rpx;
			font-weight: 600;
		}
	}
}
</style>