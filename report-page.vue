<template>
	<view class="page bg_image_default">
		<nav-bar :title="option.type == `13` ? `体检报告` : option.type == `14` ? `病案报告` : ``"></nav-bar>
		<view class="box1" v-for="(value, key) in list" :key="key" :title="key" :name="key">
			<view class="title-box" @click.stop="onChangeDetail(key)">
				<view class="titleCss">{{ key }}</view>
				<u-icon name="arrow-down" size="30" v-if="iscollapse(key)"></u-icon>
				<u-icon name="arrow-up" size="30" v-else></u-icon>
			</view>
			<view v-if="iscollapse(key)">
				<view class="item-Css" v-for="(item, index) in value" :key="index" @click.stop="onReport(item)">
					<view class="itemLeft">
						<view class="item-name">{{ item.medicalReportName }}</view>
						<view class="item-time" v-if="item.institution">
							检查机构：
							<view class="text">{{ item.institution || '' }}</view>
						</view>
						<view class="item-time">
							检查时间：
							<view class="text">{{ item.checkDate }}</view>
						</view>
						<view class="item-time" v-if="item.abnormalItemNames">
							<view class="text" style="color: #f00">异常项：{{ item.abnormalItemNames }}</view>
						</view>
					</view>
					<uv-icon name="arrow-right" color="#333" size="26"></uv-icon>
				</view>
			</view>
		</view>
		<view class="positionF" @click="bcunto">添加报告</view>
	</view>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { onLoad, onShow } from '@dcloudio/uni-app'
import { getCheckDate } from '@/api/healthHome'

// Reactive data
const collapseList = ref([])
const list = ref([])
const option = reactive({
	type: '',
})

// Lifecycle hooks
onLoad((loadOption) => {
	option.type = loadOption.type
})

onShow(() => {
	console.log('option', option)
	list.value = []
	collapseList.value = []
	init()
})

// Methods
const init = () => {
	let userId = uni.getStorageSync('userInfo').userId
	let params = {
		userId,
		reportType: option.type == `13` ? 1 : option.type == `14` ? 2 : ``,
	}
	uni.showLoading()
	getCheckDate(params)
		.then((res) => {
			console.log(res, '检查列表')
			uni.hideLoading()
			if (res.code == 200) {
				list.value = res.data
				let arr = JSON.parse(JSON.stringify(list.value))
				collapseList.value = Object.keys(arr)
				console.log(collapseList.value, 'collapseList')
			}
		})
		.catch((err) => {
			uni.hideLoading()
		})
}

const onChangeDetail = (key) => {
	console.log(key, 'keykey')
	let findIndex = collapseList.value.findIndex((item) => item == key)
	console.log(findIndex, 'findIndexfindIndex')
	if (findIndex == -1) {
		collapseList.value.push(key)
	} else {
		collapseList.value.splice(findIndex, 1)
	}
}

const iscollapse = (key) => {
	let findIndex = collapseList.value.findIndex((item) => item == key)
	if (findIndex == -1) {
		return false
	} else {
		return true
	}
}

const onReport = (item) => {
	let id = item.medicalReportId
	// 详情页面
	uni.navigateTo({
		url: '/pages/healthHome/detailsReport' + '?type=' + option.type + '&id=' + id,
	})
}

// 去往新增报告页面
const bcunto = () => {
	uni.navigateTo({
		url: '/pages/healthHome/addReport' + '?type=' + option.type,
	})
}
</script>

<style lang="scss" scoped>
.titleCss {
	font-size: 30rpx;
	font-weight: 600;
}
.page {
	position: relative;
	min-height: 100vh;
	background-color: #e8eefd;
}
.box1 {
	background: #fff;
	border-radius: 8rpx;
	padding: 24rpx 32rpx;
	margin: 0 20rpx 24rpx;
	.title-box {
		width: 100%;
		line-height: 64rpx;
		display: flex;
		justify-content: space-between;
		border-bottom: 2rpx solid #f7f7f7;
	}
	.item-Css {
		display: flex;
		justify-content: space-between;
		align-items: center;
		//margin-bottom: 30rpx;
		border-bottom: 2rpx dashed #f7f7f7;
		padding: 20rpx 0;
		.itemLeft {
			.item-name {
				font-size: 30rpx;
				margin-bottom: 10rpx;
				color: #000;
			}
			.item-time {
				font-size: 26rpx;
				margin-bottom: 10rpx;
				.text {
					display: inline-block;
					font-size: 26rpx;
					color: #999999;
				}
			}
		}
	}
}
.box2 {
	background-color: #fff;
	border-radius: 10rpx;
}
.filter-btn {
	width: 120rpx;
	height: 70rpx;
	flex-shrink: 0;
	font-size: 28rpx;
	color: $app-color-blue;
	text-align: center;
	display: flex;
	align-items: center;
}
.positionF {
	position: fixed;
	left: 50%;
	bottom: 100rpx;
	transform: translateX(-50%);
	width: 200rpx;
	padding: 10rpx 10rpx;
	text-align: center;
	border-radius: 40rpx;
	background-color: $app-color-blue;
	color: #fff;
}
</style>