<template>
    <div>
        <main class="common-section">
            <Banner />
            <div class="main-section">
                <Title :title="$t('registration')"></Title>
                <!-- <RegistrationFee></RegistrationFee> -->
                <el-form :model="formData" class="form" ref="form" :rules="formRules" labelPosition="top"
                    require-asterisk-position="right" :show-message="true" :scroll-to-error="true"
                    :validate-on-rule-change="false">
                    <!-- <div class="registration-notice">
                        <p>{{ t('registrationReminder') }}</p> -->
                        <!-- <p v-if="formData.country === 'Taiwan'">若未填寫匯款帳號末五碼請於註冊完成後補填。</p> -->
                    <!-- </div> -->

                    <div class="registration-instructions">
                        <p class="instructions-title">報名說明</p>
                        <ol>
                            <li>本次大會採線上報名及線上刷卡繳費，完成報名資料填寫後，請依系統指示進行信用卡付款。本次不提供郵局劃撥及銀行轉帳繳費。完成線上報名及付款後，始完成大會報名程序。</li>
                            <li>預先報名至 2027/1/8 (星期五) 截止。</li>
                            <li>現場報名者：加收行政手續費 500 元。手冊及餐盒因數量有限，大會當天恕不提供。</li>
                            <li>報名本次學術大會之會員，已繳清 116 年度年費者及永久會員，可獲贈精美紀念品一份。(限大會當日本人領取，大會後恕不補發，另持委託書無法代領大會紀念品)</li>
                            <li>限本人現場簽到，請勿代簽。</li>
                            <li>根據臺灣醫療法規，針灸屬侵入性醫療行為，須由具備法定資格之醫師執行。為避免涉及醫療法規及臨床操作資格等相關疑義，本次大會及臨床技能工作坊課程不開放一般民眾報名參加，敬請見諒。</li>
                        </ol>

                        <div class="fee-status">
                            <p class="instructions-title">會員年費狀態查詢</p>
                            <p>請於報名前，先點選下方連結，確認個人會員類別及 116 年度常年會費繳納狀態。</p>
                            <p><strong>查詢方式：</strong>請以完整會員編號查詢，姓名欄位以「O」遮蔽其中一個字。</p>
                            <p>一般會員尚未繳納 116 年度常年會費者，請於大會報名時一併繳納，並勾選「本次報名繳交」。</p>
                            <a class="fee-status-link"
                                href="https://docs.google.com/spreadsheets/d/1O9IWiEuzj4-PKQrB8uT6mQoujImB9cMW/edit?usp=sharing&ouid=118060478050968866400&rtpof=true&sd=true"
                                target="_blank" rel="noopener noreferrer">點此查詢會員年費狀態</a>
                        </div>
                        <!-- <p>中華針灸醫學會 聯絡方式：04-22367990　cmedassacu@gmail.com</p> -->
                    </div>

                    <div class="main-form">
                        <ClientOnly>
                            <div class="left-seciton">
                                <el-form-item :label="t('country')" prop="country">
                                    <el-select v-model="formData.country" placeholder="Select Country" filterable>
                                        <el-option v-for="country in countryList" :key="country" :label="country"
                                            :value="country"></el-option>
                                    </el-select>
                                </el-form-item>

                                <el-form-item :label="t('chineseName')" :prop="'chineseName'"
                                    :style="{ order: getOrder('chineseName') }">
                                    <el-input v-model="formData.chineseName"></el-input>
                                </el-form-item>

                                <div class="member-name" :style="{ order: getOrder('englishName') }">
                                    <el-form-item class="first-name" required :label="t('firstName')" prop="firstName">
                                        <el-input v-model="formData.firstName" :placeholder="t('firstName')"></el-input>
                                    </el-form-item>
                                    <el-form-item class="last-name" required :label="t('lastName')" prop="lastName">
                                        <el-input v-model="formData.lastName" :placeholder="t('lastName')"></el-input>
                                    </el-form-item>

                                </div>


                                <el-form-item :label="t('idCard')" prop="idCard" :style="{ order: getOrder('idCard') }">
                                    <el-input v-model="formData.idCard" :placeholder="t('idCard')"></el-input>
                                </el-form-item>



                                <el-form-item :label="t('password')" prop="password"
                                    :style="{ order: getOrder('password') }">
                                    <el-input v-model="formData.password" type="password"
                                        :placeholder="t('password')"></el-input>
                                </el-form-item>

                                <el-form-item :label="t('confirmPassword')" prop="confirmPassword"
                                    :style="{ order: getOrder('confirmPassword') }">
                                    <el-input v-model="formData.confirmPassword" type="password"
                                        :placeholder="t('confirmPassword')"></el-input>
                                </el-form-item>
                                <el-form-item class="email required" :label="t('email')" prop="email"
                                    :style="{ order: getOrder('email') }">
                                    <el-input v-model="formData.email" :placeholder="t('email2')"
                                        :prefixIcon="Message"></el-input>
                                </el-form-item>

                                <el-form-item class="email required" :label="t('email2')" required prop="confirmEmail"
                                    :style="{ order: getOrder('confirmEmail') }">
                                    <el-input v-model="formData.confirmEmail" :placeholder="t('email2')"
                                        :prefixIcon="Message"></el-input>
                                </el-form-item>


                                <el-form-item class="required" :label="t('affiliation')" prop="affiliation"
                                    :style="{ order: getOrder('affiliation') }">
                                    <el-input v-model="formData.affiliation" :placeholder="t('affiliation')"></el-input>
                                </el-form-item>
                            </div>
                            <div class="right-section">
                                <!-- <el-form-item v-if="formData.country !== 'Taiwan'" :label="t('idCard')" prop="idCard">
                                    <el-input v-model="formData.idCard" :placeholder="t('idCard')"></el-input>
                                </el-form-item> -->

                                <el-form-item class="required" :label="t('jobTitle')" prop="jobTitle">
                                    <el-input v-model="formData.jobTitle" :placeholder="t('jobTitle')"></el-input>
                                </el-form-item>


                                <!-- <el-form-item v-if="formData.country === 'Taiwan'" :label="t('remitAccountLast5')"
                                    prop="remitAccountLast5">
                                    <el-input minlength="5" maxlength="5" v-model="formData.remitAccountLast5"
                                        :placeholder="t('remitAccountLast5')"></el-input>
                                </el-form-item> -->

                                <!-- <el-form-item v-if="formData.country === 'Taiwan'" :label="t('receipt')" prop="receipt">
                                    <el-input v-model="formData.receipt" :placeholder="t('receipt')"></el-input>
                                </el-form-item> -->


                                <div class="member-phone required">
                                    <el-form-item class="country-code" :label="t('phoneNum')" prop="countryCode">
                                        <div class="country-code-inner">
                                            <el-input :disabled="formData.country === 'Taiwan'"
                                                v-model="formData.countryCode" placeholder="Country Code"></el-input>
                                            <span>-</span>
                                        </div>
                                    </el-form-item>
                                    <el-form-item :class="'oversea-phone-num'" :label="t('phoneNum')" prop="phoneNum">
                                        <el-input v-model="formData.phoneNum"></el-input>
                                    </el-form-item>
                                </div>

                                <el-form-item :label="t('food')" prop="food">
                                    <el-radio-group v-model="formData.food">
                                        <el-radio value="葷">{{ t('foodRadio1') }}</el-radio>
                                        <el-radio value="素">{{ t('foodRadio2') }}</el-radio>
                                    </el-radio-group>
                                </el-form-item>
                                <el-form-item :label="t('foodTaboo')" prop="foodTaboo">
                                    <el-input v-model="formData.foodTaboo"></el-input>
                                </el-form-item>

                                <el-form-item :label="t('category')" prop="category">
                                    <el-select v-model="formData.category">
                                        <el-option :label="t('category1')" :value="1"></el-option>
                                        <el-option :label="t('category2')" :value="2"></el-option>
                                        <el-option :label="t('category3')" :value="3"></el-option>
                                    </el-select>
                                </el-form-item>
                                <el-form-item v-if="formData.category === 1" :label="t('membershipDues')">
                                    <el-radio-group v-model="formData.membershipDuesStatus">
                                        <el-radio value="本次報名繳交">{{ t('membershipDuesRadio1') }}</el-radio>
                                        <el-radio value="已繳交116年會費">{{ t('membershipDuesRadio2') }}</el-radio>
                                    </el-radio-group>
                                </el-form-item>

                                <el-form-item v-if="formData.category === 1 || formData.category === 2"
                                    prop="organizationNumber" :label="t('organizationNumber')">
                                    <el-input v-model="formData.organizationNumber" class="organization-number"
                                        :placeholder="t('organizationNumber')">
                                    </el-input>
                                </el-form-item>


                                <el-form-item prop="value1" label="1/23 上午場 Workshop" required>
                                    <el-radio-group v-model="formData.value1">
                                        <el-radio label="場次A (頰針)" value="WSA001"></el-radio>
                                        <el-radio label="場次B (小兒雷射真灸)" value="WSB001"></el-radio>
                                        <el-radio label="不參加" value="NONE"></el-radio>
                                    </el-radio-group>
                                </el-form-item>
                                <el-form-item prop="value2" label="1/23 下午場 Workshop" required>
                                    <el-radio-group v-model="formData.value2">
                                        <el-radio label="場次A (古典針灸)" value="WSA002"></el-radio>
                                        <el-radio label="場次B (失智症雷射真灸)" value="WSB002"></el-radio>
                                        <el-radio label="不參加" value="NONE"></el-radio>
                                    </el-radio-group> </el-form-item>
                                <el-form-item prop="value3" label="1/24 主會議(※ 壁報投稿者請報名參加 1/24 主會議)" required>
                                    <el-radio-group v-model="formData.value3">
                                        <el-radio label="參加" value="MAIN"></el-radio>
                                        <el-radio label="不參加" value="NONE"></el-radio>
                                    </el-radio-group>
                                </el-form-item>

                                <el-form-item prop="applyForCME" required v-if="formData.value3 === 'MAIN'"
                                    label="是否申請中醫師全聯會點數8點(需額外加付 TWD 800元)">
                                    <!-- <template #label>
                                        <div class="cmeLabel">
                                            <span>是否申請中醫師全聯會點數8點</span>
                                            <span>(需額外加付 TWD 800元)</span>
                                        </div>
                                    </template> -->
                                    <el-radio-group v-model="formData.applyForCME">
                                        <el-radio label="是" :value="1"></el-radio>
                                        <el-radio label="否" :value="0"></el-radio>
                                    </el-radio-group>
                                </el-form-item>

                                <el-form-item v-if="formData.applyForCME === 1" required prop="professionalNumber"
                                    :label="t('professionalNumber')">
                                    <el-input v-model="formData.professionalNumber" class="professional-number"
                                        :placeholder="t('professionalNumber')">
                                    </el-input>
                                </el-form-item>

                            </div>
                        </ClientOnly>
                    </div>
                    <el-form-item class="captcha" prop="captcha">
                        <el-input v-model="formData.verificationCode" :placeholder="t('captcha')"></el-input>
                        <div class="captcha-img">
                            <img :src="captchaData.image" alt="captcha">
                            <el-button class="refresh-btn" @click="getCaptcha"><el-icon>
                                    <ElIconRefreshRight />
                                </el-icon></el-button>
                        </div>
                    </el-form-item>
                    <el-form-item class="submit-btn">
                        <el-button type="primary" @click="submit(form)">{{ t('submit') }}</el-button>
                    </el-form-item>
                </el-form>
            </div>
        </main>

    </div>
</template>

<script lang="ts" setup>

import type { FormInstance, FormRules } from 'element-plus'
import { Lock, Message } from '@element-plus/icons-vue'
import { useLang } from '@/composables/useLang'
import Banner from '@/components/layout/Banner.vue';
import Title from '@/components/layout/Title.vue';
import countries from '@/assets/data/countries.json'
import RegistrationFee from './registration-fee.vue';

useSeoMeta({
    title: 'Registration - CMAAS 2027  ',
    description: 'Explore the registration details for the CMAAS 2027  . Find information on personal , early-bird discounts, and payment methods.',
    keywords: 'Registration,CMAAS,CMAAS 2027,2027 CMAAS'
})


const { t } = useI18n()
const countryList = ref(countries);
const router = useRouter()
const { isLogin } = useAuth()

/**-------------------------------匯款帳號末5碼校驗----------------------------- */


const validateRemitAccount = (rule: any, value: string, callback: any) => {
    if (!value) {
        callback()
    } else if (value.length !== 5) {
        callback(new Error(t('remitAccountLast5Validate2')))
    } else if (!/^\d{5}$/.test(value)) {
        callback(new Error(t('remitAccountLast5Validate2')))
    }
    else {
        callback()
    }
}

const validateChineseName = (rule: any, value: string, callback: any) => {
    if (formData.country === 'Taiwan' && !value) {
        callback(new Error(t('pleaseEnterChineseName')))
    }
    else {
        callback()
    }
}

const cleanRemitAccount = () => {
    formData.remitAccountLast5 = ''
}

const getOrder = (field: string): number => {
    const country = formData.country;

    const sequence: Record<'Taiwan' | 'Other', Record<string, number>> = {
        'Taiwan': {
            'chineseName': 1,
            'englishName': 2,
            'idCard': 3,
            'password': 4,
            'confirmPassword': 5,
            'email': 6,
            'confirmEmail': 7,
            'affiliation': 8,
        },
        'Other': {
            'englishName': 1,
            'chineseName': 2,
            'email': 3,
            'confirmEmail': 4,
            'password': 5,
            'confirmPassword': 6,
            'idCard': 7,
            'affiliation': 8,
        }
    }

    const countryKey: 'Taiwan' | 'Other' = country === 'Taiwan' ? 'Taiwan' : 'Other';
    const contryConfig = sequence[countryKey];

    return contryConfig[field] || 0;
}

const codeMap: Record<string, number> = {
    A: 10,
    B: 11,
    C: 12,
    D: 13,
    E: 14,
    F: 15,
    G: 16,
    H: 17,
    I: 34,
    J: 18,
    K: 19,
    L: 20,
    M: 21,
    N: 22,
    O: 35,
    P: 23,
    Q: 24,
    R: 25,
    S: 26,
    T: 27,
    U: 28,
    V: 29,
    W: 32,
    X: 30,
    Y: 31,
    Z: 33,
};

const value1 = ref()
const value2 = ref()
const value3 = ref()
const workshopCodes = ref<string[]>([])

const checkCkDigit = (rule: any, value: string, callback: any) => {
    if (formData.country !== 'Taiwan') {
        callback()
        return
    }
    if (!value) callback(new Error(t('idCardValidate')))
    if (value && formData.country === 'Taiwan') {
        console.log('checkCkDigit', value)

        if (!/^[A-Z][0-9]{9}$/.test(value)) {
            callback({ valid: false, message: t('idCardValidate2') });
        }

        const placeCode = codeMap[value[0]];
        if (!placeCode) {
            callback({ valid: false, message: t('idCardValidate2') });
        }

        const bodyCode = value.substring(1, 9);
        const lastCode = value[9];
        const calHead = (num: number): number =>
            Math.floor(num / 10) * 1 + (num % 10) * 9;
        const calBody = (code: string): number => {
            let sum = 0;
            for (let i = 0; i < code.length; i++) {
                sum += parseInt(code[i]) * (8 - i);
            }
            return sum;
        };
        const idSum =
            calHead(placeCode) + calBody(bodyCode) + parseInt(lastCode) * 1;
        const isValid = idSum % 10 === 0;
        if (!isValid) {
            callback({ valid: false, message: t('idCardValidate2') });
        } else {
            callback();
        }
    } else {
        callback();
    }


}


/**-------------------------------取得驗證碼----------------------------- */

const captcha = ref('')
const captchaData = reactive({
    image: '',
    key: ''
})


const getCaptcha = async () => {
    let res = await CSRrequest.get('/member/captcha')
    console.log(res)
    Object.assign(captchaData, res.data)
    formData.verificationKey = captchaData.key
}






/**-------------------------------表單區塊----------------------------- */
interface formData {
    title: string,
    firstName: string,
    lastName: string,
    chineseName: string,
    email: string,
    confirmEmail: string,
    password: string,
    confirmPassword: string,
    affiliation: string,
    jobTitle: string,
    country: string,
    idCard: string,
    remitAccountLast5: string,
    phone: string,
    countryCode: string,
    phoneNum: string,
    category: number,
    receipt: string,
    food: string,
    foodTaboo: string,
    categoryExtra: string,
    verificationCode: string,
    verificationKey: string,
    professionalNumber: string,
    organizationNumber: string,
    workshopCodes: string[],
    value1?: string,
    value2?: string,
    value3?: string,
    membershipDuesStatus: string,
    applyForCME: number,
}

const form = ref<FormInstance>()

const formData = reactive<formData>({
    title: 'Prof.',
    firstName: '',
    lastName: '',
    chineseName: '',
    email: '',
    confirmEmail: '',
    password: '',
    confirmPassword: '',
    affiliation: '',
    jobTitle: '',
    idCard: '',
    country: 'Taiwan',
    remitAccountLast5: '',
    phone: '',
    countryCode: '886',
    phoneNum: '',
    receipt: '',
    category: 1,
    food: '葷',
    foodTaboo: '',
    categoryExtra: '',
    verificationCode: '',
    verificationKey: '',
    professionalNumber: '',
    organizationNumber: '',
    workshopCodes: [],
    value1: undefined,
    value2: undefined,
    value3: undefined,
    membershipDuesStatus: '本次報名繳交',
    applyForCME: 0
})


/**---------------------- */

const cleanCategoryExtra = (item: any) => {
    item.categoryExtra = ''
}


// 會員編號僅一般會員、永久會員需填寫；116年長年會費僅一般會員需選擇
watch(() => formData.category, (category) => {
    if (category !== 1 && category !== 2) {
        formData.organizationNumber = ''
    }
    if (category !== 1) {
        formData.membershipDuesStatus = ''
    } else if (!formData.membershipDuesStatus) {
        formData.membershipDuesStatus = '本次報名繳交'
    }
})


const vaildConfirmPassword = (rule: any, value: string, callback: any) => {

    if (!value) {
        callback(new Error(t('confirmPasswordValidate')))
    } else if (value !== formData.password) {
        callback(new Error(t('confirmPasswordValidate2')))
    } else {
        callback()
    }
}


const checkEmail = (rule: any, value: string, callback: any) => {
    if (!value) {
        callback(new Error(t('confirmEmail')))
    } else if (value !== formData.email) {
        callback(new Error(t('confirmEmailValidate')))
    } else {
        callback()
    }
}


const formRules = computed<FormRules>(() => ({
    title: [{ required: true, message: t('titleValidate'), trigger: 'change' }],
    firstName: [{ required: true, message: t('firstNameValidate'), trigger: 'blur' }],
    lastName: [{ required: true, message: t('lastNameValidate'), trigger: 'blur' }],
    email: [{ required: true, message: t('emailValidate'), trigger: 'blur' }, { type: 'email', message: t('emailValidate2'), trigger: 'blur' }],
    confirmEmail: [{ validator: checkEmail, trigger: 'blur' }],
    password: [{ required: true, message: t('passwordValidate'), trigger: 'blur' }],
    chineseName: [{ required: formData.country === 'Taiwan', message: t('chineseNameValidate'), trigger: 'blur' }],
    confirmPassword: [{ required: true, validator: vaildConfirmPassword, trigger: 'blur' }],
    affiliation: [{ required: true, message: t('affiliationValidate'), trigger: 'blur' }],
    jobTitle: [{ required: true, message: t('jobTitleValidate'), trigger: 'blur' }],
    idCard: [{ required: formData.country === 'Taiwan', validator: checkCkDigit, trigger: 'blur' }],
    country: [{ required: true, message: t('countryValidate'), trigger: 'change' }],
    countryCode: [{ required: true, message: t('countryCodeValidate'), trigger: 'blur' }],
    phoneNum: [{ required: true, message: t('phoneNumValidate'), trigger: 'blur' }],
    category: [{ required: true, message: t('categoryValidate'), trigger: 'change' }],
    remitAccountLast5: [{ required: false, validator: validateRemitAccount, trigger: 'blur' }],
    organizationNumber: [{ required: formData.category === 1 || formData.category === 2, message: t('organizationNumberValidate'), trigger: 'blur' }],
    value1: [{ required: true, message: t('workshopValidate'), trigger: 'change' }],
    value2: [{ required: true, message: t('workshopValidate'), trigger: 'change' }],
    value3: [{ required: true, message: t('workshopValidate'), trigger: 'change' }],
    applyForCME: [{ required: formData.value3 === 'MAIN', message: '請選擇是否申請中醫學分', trigger: 'change' }],
    professionalNumber: [{ required: formData.applyForCME === 1, message: '未填寫中醫師證號', trigger: 'blur' }]
}))

const getWorkshopName = (code?: string) => {
    switch (code) {
        case 'WSA001':
            return '場次A (頰針)'
        case 'WSB001':
            return '場次B (小兒雷射真灸)'
        case 'WSA002':
            return '場次A (古典針灸)'
        case 'WSB002':
            return '場次B (失智症雷射真灸)'
        case 'MAIN':
            return '參加'
        default:
            return '不參加'
    }
}


const submit = async (formEl: FormInstance | undefined) => {
    if (!formEl) return;
    // console.log(valid)
    formEl.validate(async (valid: any) => {
        if (valid) {

            // 每次送出都重新組場次代碼，避免送出失敗後重送造成重覆累加
            formData.workshopCodes = [formData.value1, formData.value2, formData.value3]
                .filter((code): code is string => !!code && code !== 'NONE')

            // 三個場次皆選「不參加」時不允許送出
            if (formData.workshopCodes.length === 0) {
                ElNotification.warning({
                    title: '無法送出',
                    message: '請至少選擇參加一個場次',
                    duration: 3000,
                });
                return
            }

            const feePreviewRes = await CSRrequest.post('/member/fee-preview', {
                body: {
                    country: formData.country,
                    category: formData.category,
                    workshopCodes: formData.workshopCodes,
                    membershipDuesStatus: formData.membershipDuesStatus,
                    applyForCME: formData.applyForCME,
                    professionalNumber: formData.professionalNumber,
                }
            })

            if (feePreviewRes.code !== 200) {
                ElNotification.error({
                    title: 'Failed',
                    message: feePreviewRes.msg || '費用試算失敗，請稍後再試',
                    type: 'error',
                    duration: 3000,
                });
                return
            }

            const feeRows = feePreviewRes.data.items
                .map((item: any) => `${item.name}：TWD ${item.amount.toLocaleString()}`)
                .join('<br>')

            const confirmContent = `
            <p style="font-weight:600;margin:0 0 6px;">報名場次</p>
            1 / 23 上午 Workshop：${getWorkshopName(formData.value1)} <br>
            1 / 23 下午 Workshop：${getWorkshopName(formData.value2)} <br>
            1 / 24 主會議：${getWorkshopName(formData.value3)}
            <hr style="margin:12px 0;border:none;border-top:1px solid #dcdcdc;">
            <p style="font-weight:600;margin:0 0 6px;">金額確認</p>
            ${feeRows} <br>
            <p style="text-align:right;font-weight:700;margin:6px 0 0;">總金額：TWD ${feePreviewRes.data.totalAmount.toLocaleString()}</p>
            <p style="margin-top:12px;">請確認以上場次與費用是否正確，送出後將無法自行修改。</p>
            `
            ElMessageBox.confirm(
                confirmContent,
                t('confirm'),
                {
                    dangerouslyUseHTMLString: true,
                    confirmButtonText: t('confirm'),
                    cancelButtonText: t('cancel'),
                    type: 'warning',
                }
            ).then(async () => {
                formData.phone = formData.countryCode + '-' + formData.phoneNum;
                console.log('submit!', formData)
                let res = await CSRrequest.post('/member', {
                    body: formData
                })

                console.log(res)
                if (res.code === 500) {
                    getCaptcha()
                    formData.verificationCode = ''
                    ElNotification.error({
                        title: 'Failed',
                        message: res.msg,
                        type: 'error',
                        duration: 3000,
                    });
                    return
                }

                if (res.data?.isLogin) {
                    localStorage.setItem(res.data.tokenName, 'Bearer ' + res.data.tokenValue);
                    ElNotification.success({
                        title: 'Success',
                        message: t('registrationSuccess'),
                        type: 'success',
                        duration: 3000,
                    });
                    useAuth().checkLoginState();

                    router.push('/member-center');
                }

                formEl.resetFields()
            }).catch(() => {
                ElNotification.info({
                    title: 'Info',
                    message: t('cancelSubmit'),
                    type: 'info',
                    duration: 3000,
                });
            });


        } else {
            console.log('error submit!!')
            return false;
        }
    })
}

const listenKeydown = (event: KeyboardEvent) => {
    if (event.key === 'Enter') {
        submit(form.value)
    }
}

const { setting } = useSetting();
watch(() => setting.value, () => {
    if (setting.value && !setting.value.isRegistrationOpen) {
        router.push("/registration-fee");
        ElNotification({
            title: 'Notice',
            message: t('registrationClosed'),
            type: 'warning',
            duration: 5000
        });
    }
}, { immediate: true })




/**---------------------- */
onMounted(() => {
    getCaptcha()
    window.addEventListener('keydown', listenKeydown)

    if (isLogin.value) {
        ElNotification.info({
            title: 'Info',
            message: t('alreadyLogin'),
            type: 'info',
            duration: 3000,
        });
        router.push('/')
    }
})

onUnmounted(() => {
    window.removeEventListener('keydown', listenKeydown)
})
</script>
<style lang="scss" scoped>
.common-section {
    font-family: $common-section-font-family;

    .title-section {
        margin: 1rem auto;
        text-align: center;

        .title {
            font-size: 2.5rem;
            font-weight: 600;
            color: $main-color;

        }
    }


    .content {
        margin: 1rem auto;
        text-align: center;

        h1 {
            font-size: 2.5rem;
            font-weight: 600;
            color: $main-color;
        }
    }

    .form {
        width: 60%;
        margin: 1rem auto;
        font-weight: 600;

        @media screen and (max-width: 768px) {
            width: 90%;
        }

        .registration-notice {
            margin-bottom: 1.5rem;
            padding: 0.9rem 1rem;
            border: 1px solid $main-color;
            border-radius: 14px;
            background: linear-gradient(180deg, $main-color 0%, #a4cceb 100%);
            color: white;
            font-size: 0.95rem;
            line-height: 1.6;
        }

        .registration-instructions {
            margin-bottom: 1.5rem;
            padding: 0.9rem 1rem;
            border: 1px solid $main-color;
            border-radius: 14px;
            font-size: 0.95rem;
            line-height: 1.7;

            .instructions-title {
                font-size: 1.1rem;
                margin-bottom: 0.4rem;
            }

            ol {
                padding-left: 1.4rem;
                margin: 0 0 0.5rem;
            }

            .fee-status {
                margin-top: 0.8rem;
                padding-top: 0.8rem;
                border-top: 1px dashed $main-color;

                p {
                    margin: 0 0 0.3rem;
                }

                .fee-status-link {
                    display: inline-block;
                    margin-top: 0.4rem;
                    padding: 0.4rem 1rem;
                    border-radius: 8px;
                    background-color: #1C4587;
                    color: white;
                    text-decoration: none;
                    font-weight: 600;

                    &:hover {
                        opacity: 0.85;
                    }
                }
            }
        }

        :deep(.el-form-item__label) {
            font-size: 1.3rem;
            font-weight: 600;
            text-wrap: wrap;
            // color: #1C4587;
        }

        :deep(.cmeLabel) {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .member-title {
            display: flex;
            align-items: center;

            :deep(.el-form-item__label) {
                margin: 0 1rem 0 0;
                text-align: center;
            }
        }

        .main-form {
            display: flex;
            gap: 5rem;
            text-wrap: nowrap;

            @media screen and (max-width: 768px) {
                flex-direction: column;
                gap: 2rem;

            }


            .left-seciton {
                flex: 1;
                display: flex;
                flex-direction: column;


                .member-name {
                    display: flex;
                    justify-content: space-between;

                    .first-name {
                        flex: 1;
                        margin-right: 1rem;
                    }

                    .last-name {
                        flex: 1;
                    }
                }


            }

            .right-section {
                flex: 1;
                display: flex;
                flex-direction: column;

                .member-phone {
                    display: flex;
                    gap: 2rem;

                    @media screen and (max-width: 768px) {
                        gap: 0.5rem;
                    }

                    .country-code {
                        flex: 1;

                        @media screen and (max-width: 768px) {
                            flex: 0 0 8rem;
                            min-width: 8rem;
                        }

                        .country-code-inner {
                            display: flex;
                            align-items: center;
                            gap: 2rem;

                            @media screen and (max-width: 768px) {
                                gap: 0.5rem;
                            }

                            :deep(.el-input) {
                                flex: 2;
                                min-width: 0;
                            }
                        }

                    }

                    .oversea-phone-num {
                        flex: 2;

                        :deep(.el-form-item__label) {
                            color: white;
                            position: relative;

                            &::after {
                                position: absolute;
                                content: '國碼+電話號碼';
                                color: red;
                                font-size: 0.7rem;
                                right: 0;
                            }
                        }
                    }

                    .domestic-phone-num {
                        flex: 2;

                        :deep(.el-form-item__label) {
                            color: white;
                            position: relative;

                            &::after {
                                position: absolute;
                                content: '國碼+電話號碼';
                                color: red;
                                font-size: 0.7rem;
                                right: 0;
                            }
                        }
                    }
                }

                .category {

                    :deep(.el-radio-group) {
                        flex-direction: column;
                        display: flex;
                        justify-content: flex-start;
                        align-items: flex-start;

                    }

                    :deep(.el-form-item__error) {
                        // color: black;
                        position: absolute;
                        top: 0.5rem;
                        left: 10rem;

                        @media screen and (max-width: 768px) {
                            left: 13rem;
                        }
                    }

                    :deep(.el-select) {
                        width: 150px;
                    }

                }

            }
        }

        .captcha {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 1rem;
            margin: 0 auto;
            width: 80%;

            :deep(.el-form-item__content) {
                display: flex;
                justify-content: center;
                gap: 1rem;

                @media screen and (max-width: 768px) {
                    flex-direction: column;
                    gap: 1rem;

                }
            }

            :deep(.el-input) {
                width: 10rem;
            }

            .captcha-img {
                display: flex;
                align-items: center;
                gap: 1rem;

                @media screen and (max-width: 768px) {
                    flex-direction: column;
                    gap: 1rem;

                }

                .refresh-btn {
                    border: none;
                    background-color: white;
                    font-size: 1.5rem;
                    color: #D86C7C;

                    &:hover {
                        background-color: white;
                        color: #D86C7C;
                    }
                }


                img {
                    width: 10rem;
                }
            }

        }

        .submit-btn {
            display: flex;
            justify-content: center;
            text-align: center;
            margin-top: 2rem;

            .el-button {
                // width: 10%;
                margin: 0 auto;
                background-color: #DD6777;
                border: none;
                border-radius: 5px;
            }
        }
    }

    :deep(.el-input__wrapper) {
        border-radius: 10px;
    }


    .credit-box {
        display: flex;
        justify-content: center;
        margin-inline: auto;
        width: 80%;
        gap: 5rem;

        @media screen and (max-width: 1024px) {
            // flex-direction: column;
            gap: 2rem;
        }

        @media screen and (max-width: 768px) {
            flex-direction: column;

            gap: 2rem;

        }

        @media screen and (max-width: 375px) {
            flex-direction: column;
            align-items: center;
            gap: 2rem;
        }

        .credit-point-box {
            justify-content: center;
            align-items: flex-start;
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
            font-weight: bold;
            font-size: 1.5rem;
            color: $main-color;

            @media screen and (max-width: 768px) {
                width: 100%;
                font-size: 1.2rem;
            }


            ul {
                list-style-type: none;
                display: flex;
                flex-direction: column;
                gap: 0.5rem;

                p {
                    padding-left: 2rem;
                }

                @media screen and (max-width: 768px) {
                    margin-inline: auto;
                }
            }

            .title {
                font-size: 2.5rem;
                font-weight: 700;
                margin: 0rem 0 1rem 0;
                color: $main-color;


            }


            .score {
                color: #D27DA6;
            }
        }

        .image-box {
            width: 30%;
            display: flex;
            justify-content: flex-start;
            align-items: center;

            @media screen and (max-width: 768px) {
                width: 100%;
                justify-content: center;
                margin-top: 2rem;
                display: none;
            }

            img {
                width: 100%;
                max-width: 20rem;
                height: auto;
            }
        }
    }

    .reminder {
        text-align: center;
        font-size: 1.2rem;
        color: #D86C7C;
        margin: 1rem auto;
    }
}
</style>